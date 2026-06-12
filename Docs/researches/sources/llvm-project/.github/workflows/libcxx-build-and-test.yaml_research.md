# Research: sources/llvm-project/.github/workflows/libcxx-build-and-test.yaml

## Purpose
Runs libc++ build and test matrices across Linux stages, macOS, and Windows.

## Important APIs/data structures
Jobs `stage1`, `stage2`, `stage3`, `macos`, and `windows` use matrices of libc++ configurations and compilers.

## Control flow
Linux stages run buildkite-style libc++ CI scripts in containerized environments, macOS runs native build/test configs, and Windows installs LLVM/llvm-mingw/MSVC prerequisites before testing.

## Dependencies
Depends on libc++ CI scripts, Docker/container images, LLVM toolchains, MSVC setup, llvm-mingw, and artifact upload for results.

## Integration points
Primary precommit and scheduled quality gate for libc++, libc++abi, and related runtimes.

## Risks
Large matrix can be costly; compiler/container pin drift and platform bootstrap steps are common breakpoints.

## Test/build signals
Per-configuration test result artifacts and job pass/fail state are the signals.
