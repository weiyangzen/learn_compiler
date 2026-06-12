# Research: sources/llvm-project/libcxx/utils/libcxx-lit

## Purpose
`libcxx-lit` is a small Bash wrapper that builds libc++ test dependencies and then runs `llvm-lit` from a specified build directory.

## Important APIs and Data Structures
The script exposes a command-line interface: `[-h|--help]`, `[-b|--bootstrap]`, `<build-directory>`, and remaining lit options/tests. The `type` shell variable selects the CMake target prefix: `cxx` by default or `runtimes` for bootstrap builds.

## Control Flow
It handles help, optional bootstrap mode, validates that a build directory is present, warns about bootstrap prefix behavior, runs `cmake --build "${build_dir}" --target ${type}-test-depends`, then executes `"${build_dir}/bin/llvm-lit" ${@}` with the remaining arguments.

## Dependencies
It depends on Bash, `cmake`, a configured LLVM/libc++ build tree, and `llvm-lit` under the build directory. Bootstrap mode assumes the runtimes build naming convention.

## Integration Points
The wrapper is a developer convenience entry point for libc++ tests. It integrates with CMake test dependency targets and the lit test suite rather than implementing test semantics itself.

## Risks
Arguments passed to `llvm-lit` are expanded with `${@}` unquoted, so unusual whitespace in arguments can split unexpectedly. The script assumes `llvm-lit` is in `build_dir/bin`. Bootstrap mode only prints guidance and does not add the required lit prefix itself.

## Test/Build Signals
Successful `cmake --build ... cxx-test-depends` or `runtimes-test-depends` followed by `llvm-lit` execution is the expected signal. Usage output is the signal for invalid or help invocations.
