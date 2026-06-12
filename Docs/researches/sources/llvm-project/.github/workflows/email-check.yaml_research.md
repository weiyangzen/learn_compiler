# Research: sources/llvm-project/.github/workflows/email-check.yaml

## Purpose
Detects pull requests opened with GitHub private noreply author emails and prepares an explanatory PR comment.

## Important APIs/data structures
Single `validate_email` job outputs a `comments` JSON artifact consumed by `issue-write.yml`.

## Control flow
On PR open, it checks out the PR head SHA, extracts the author email with `git show`, writes an empty comments file, replaces it with a warning comment if the email ends in `noreply.github.com`, and uploads `workflow-args`.

## Dependencies
Uses checkout, git, upload-artifact, and downstream `issue-write.yml` to post comments.

## Integration points
Feeds LLVM contribution-policy guidance into the shared PR comment pipeline.

## Risks
Only checks the latest commit author on PR open; later commits or multiple-author histories may not be covered.

## Test/build signals
Artifact content and downstream comment posting are the observable signals.
