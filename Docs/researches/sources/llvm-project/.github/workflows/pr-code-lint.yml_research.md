# Research: sources/llvm-project/.github/workflows/pr-code-lint.yml

## Purpose
Runs code lint checks for changed pull request files.

## Important APIs/data structures
Single `code_linter` job configures/codegens minimal build state before linting.

## Control flow
It checks out sources, finds changed files, runs configuration/codegen required by linters, executes lint scripts, and uploads comments/results.

## Dependencies
Depends on changed-files, CMake/Ninja or project codegen tooling, LLVM lint scripts, and artifact upload.

## Integration points
Targets style and semantic lint feedback for PRs while routing comments through issue-write.

## Risks
Codegen step can be expensive or fragile; lint scope is only as good as changed-file filtering.

## Test/build signals
Linter exit code plus uploaded `workflow-args` are the signals.
