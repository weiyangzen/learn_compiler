# Research: sources/llvm-project/.github/workflows/pr-code-format.yml

## Purpose
Checks formatting of changed pull request files.

## Important APIs/data structures
Single `code_formatter` job uses changed-files output and uploads `workflow-args` comments.

## Control flow
The job checks out sources, gets changed files, prints listed files, runs formatting checks through LLVM git tooling, and uploads comment arguments for downstream posting.

## Dependencies
Depends on changed-files action, LLVM formatting scripts, formatter tooling container/image, and issue-write artifact convention.

## Integration points
Provides contributor feedback without giving PR jobs direct write access.

## Risks
Changed-file selection and formatter availability determine coverage; comments rely on downstream issue-write workflow.

## Test/build signals
Formatter exit code and `workflow-args` artifact are the signals.
