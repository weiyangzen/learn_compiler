# Research: sources/llvm-project/.github/workflows/docs.yml

## Purpose
Builds LLVM subproject documentation for changed documentation paths.

## Important APIs/data structures
Single `check-docs-build` job uses `tj-actions/changed-files` outputs to gate per-subproject CMake/Ninja documentation builds.

## Control flow
After checkout, the workflow detects which documentation areas changed, installs Python and system dependencies, creates `built-docs`, conditionally builds docs for LLVM, Clang, clang-tools-extra, LLDB, libunwind, libcxx, libc, LLD, OpenMP, Polly, and Flang, then uploads the aggregate artifact.

## Dependencies
Uses setup-python 3.14, `llvm/docs/requirements-hashed.txt`, CMake, Ninja, swig, graphviz, changed-files, and upload-artifact.

## Integration points
Provides PR and main-branch validation for documentation across LLVM projects and runtimes.

## Risks
Each subproject has different CMake roots and doc targets; changed-file detection based on `HEAD~1` can be fragile outside normal PR/push history.

## Test/build signals
Successful Sphinx/CMake doc targets and artifact `docs-output` are the signals.
