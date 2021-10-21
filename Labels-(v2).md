We use the following labels to denote various attributes of the issue. 

TLDR; if you're not part of the docs team, just add `status/triage` to the ticket, and we'll take care of it. 

## Size Labels

Size labels denote the final work's estimates. Note that this is not equal to effort, but just a crude estimate of the final product size. A single line of change may need more effort than writing hundreds of lines. This is more about communicating the expected change in the site, rather than the required effort. 

- `size/S`: For text, it's less ~10 lines of changes. For diagrams, 1-4 elements. For video, it's less than 20 seconds. 

- `size/M`: For text, ~10-50 lines of changes. For diagrams, it 5-10 elements. For video, ~1 minute. 

- `size/L`: For text, 50-200 lines of changes. For diagrams, 10-40 elements. For video ~5 minutes. 

- `size/XL`: For text, 200-1000 lines of changes. For diagrams, 40-100 elements. For video ~20 minutes. 

- `size/XXL`: For text, 1000-10000 lines of changes. For diagrams 100-1000 elements. For video ~5 hours. 

- `size/EPIC`: For the long-term issues where we can't estimate the size directly. 

Note that, in most cases `size/L`, `size/XL`, `size/XXL`, `size/EPIC` issues are meant to be split into smaller issues. 

## Status Labels

- `status/triage`: The initial status of the issue where we decide what to do with it. All issues are required to have a `size/`, `status/` and `team/` label to end to process normally, or move to `status/duplicate`, `status/invalid`, `status/wontfix`, `status/abandoned`.

- `status/researching`: If the issue is related to some research, or we need to decide on some questions regarding the issue, or if we can't plan due to some undecided topics, the issue is set to this. Note that `size/` is a very crude estimate in this case. 

- `status/planning`: If the issue needs to be split into smaller issues, spans more than one page, needs cooperation with the core team, etc. we use this label that we're planning this issue to its concrete steps. 

- `status/creating`: Writing the initial draft, shooting the video, creating the diagram, etc. This status denotes we started to do the actual work and didn't ask for review yet. You may get earlier feedback and create draft PRs for your work to discuss in this status. Normally, the status should be moving to `in-review`, but you may wish to cancel, replan, return to research if you see it's not yet the time for actual work. 

- `status/in-review`: When you submit the PR (or other kind of work) for review, please set the status to this one. You can also use this in PRs to flag you've finished revising. 

- `status/revising`: This is for the PRs that are under revision. Reviewers are supposed to wait until you revise the PR for another cycle of review. 

- `status/waiting-core-merge`: When a feature is added to the core and its documentation reviewed and done, but the core feature is not yet merged, we set to the status to `waiting-core-merge`.

- `status/blocked`: If the progress (in `creating` or `revising`) is blocked due to some internal or external factor more than 3 days, please set to this one, so that we can take a deeper look into it. 

- `status/abandoned`: If we can't find time to do something, we abandon them. This is to maintain our focus. We can later search the closed and abandoned issues, and try to work on them. 

- `status/wontfix`: If the issue is real but we decided not to fix it, we set to this and close. 

- `status/invalid`: If the issue is not real, we set to this and close. 

- `status/duplicate`: If the issue is a duplicate issue of an earlier one, we set the status to this. Please also link the earlier issue while setting the status to this. 

## Team Labels

- `team/docs`

- `team/devrel`

- `team/core`

- `team/studio`

- `team/web` 

- `team/exec`

- `team/dvclive`

## Priority Labels

- `p0-critical`

- `p1-important` 

- `p2-nice-to-have`


## Automated Navigation Labels

The following labels are intended to be created by scripts for faster navigation and filtering. If you create the titles conforming to the rules, they are put to the issue periodically. You don't need to put them every time you create an issue. 

- `content/start`: Issues with the title beginning with `start:` or `get-started:`

- `content/guide`: Issues with the title beginning with `guide:` or `user-guide:`

- `content/cases`: Issues with the title beginning with `cases:` or `use-cases:`

- `content/ref`: Issues with the title beginning with `ref:`, `cmd:` or `cmd ref:`

- `content/blog`: Issues with the title beginning with `blog:`

- `content/dvclive`: Issues with the title beginning with `dvclive:`

- `content/studio`: Issues with the title beginning with `studio:`

## Additional Labels

You may want to add additional labels like `bug` or `feature-request`. These are not required and don't always have clear semantics, (what's a bug in a documentation context?), but can be used to signal some specific attributes of issues. 