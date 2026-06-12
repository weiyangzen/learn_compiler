# Research: sources/llvm-project/.github/workflows/libclang-python-tests.yml

## Purpose
Builds libclang and runs Python binding unit tests.

## Important APIs/data structures
Single `check-clang-python` job with Python setup and ccache.

## Control flow
The job configures/builds the needed clang/libclang components and executes the Python binding tests.

## Dependencies
Depends on setup-python, ccache-action, CMake/Ninja, libclang, and Python test infrastructure.

## Integration points
Validates that libclang ABI/API remains usable from Python bindings.

## Risks
Python version and library path setup can cause platform-specific failures.

## Test/build signals
Build completion and Python unit test success are the signals.
