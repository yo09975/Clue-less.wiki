# Blue Barracudas Project Plan

## Work-breakdown Structure

## Increments
### Skeletal
### Minimal
### Target
### Dream

## Schedule

## Risk Assessment Plan

## Quality Plan
### Quality Assurance
### Testing
Use pytest (https://docs.pytest.org/en/latest/) for unit testing
- All test files should be stored in a file directory that corresponds to the code it tests, and should be prefixed with the word "test_".  For example, the file ./src/server/helloworld.py would be tested by the file ./test/server/test_helloworld.py.
- All tests functions should begin with the prefix "test_" and test a single condition.  The name of the test should be descriptive of what code and use case of that code it tests.
Upon discovery of a bug, a test should be written to recreate it.  That test should remain after the bug is fixed, unless it no longer applies.
- Tests should be executed independently of other tests.  State-dependent testing can be achieved with setup and teardown functions prior to and after the test is executed.

Jenkins jobs will run nightly and potentially whenever changes are merged into master.  These jobs include unit tests, code coverage metrics, and style metrics.  Reports will be logged and tracked over the lifecycle of the project, and reported to appropriate Slack channels upon execution.

### Configuration Management
#### Version Control System
The project will utilize the git version control system and adhere to the following standards
1. Each contributor will commit their code using their own credentials
1. Commits to the project should be small and individually testable
1. Commit messages will follow the format at https://chris.beams.io/posts/git-commit/
1. Each feature shall be developed in a separate feature branch
1. Each feature branch shall be prefixed with the issue number
1. Feature branches must be reviewed by at least one other contributor before they can merged into a baseline
1. Baseline merges will be performed by the CM lead
1. The CM will reject merge requests for branches with non-linear histories. See: http://www.bitsnbites.eu/a-tidy-linear-git-history/
#### Project Workflow
The project will follow the scrum methodology. We will operate in two calendar week sprints that begin on a Monday and end on a Friday. Sprint planning sessions will be on Monday and the sprint retrospective will occur on Thursdays. The time and frequency of "stand up" scrum meetings will be determined amongst the subteams.

