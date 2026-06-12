# Research: sources/llvm-project/.github/workflows/libcxx-check-generated-files.yml

## Purpose
Checks that libc++ generated files are up to date.

## Important APIs/data structures
Single `check_generated_files` job installs C++ tooling with `aminya/setup-cpp`.

## Control flow
On libc++ PR changes, it checks out sources, installs dependencies, and runs the generated-file validation command.

## Dependencies
Depends on checkout, setup-cpp, and libc++ generation/check scripts.

## Integration points
Prevents generated headers or tables from drifting from their source generators.

## Risks
Generator dependencies can change without workflow updates; failures require contributors to regenerate files locally.

## Test/build signals
The generated-file check command is the signal.
