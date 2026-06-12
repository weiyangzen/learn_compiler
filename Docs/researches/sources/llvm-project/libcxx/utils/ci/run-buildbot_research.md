# Research: sources/llvm-project/libcxx/utils/ci/run-buildbot

## Purpose
Main libc++ CI dispatcher that configures and runs many build/test configurations by builder name.

## Important APIs/Data Structures
CLI --llvm-root/--build-dir, env CC/CXX/CCACHE, helpers step/endstep/error/clean/generate-cmake*/check-runtimes/check-abi-list/test-armv7m-picolibc, large builder case statement.

## Control Flow
After validating compilers and printing tool versions, it selects a builder case. Cases clean the build dir, configure CMake with cache files or platform params, run Ninja targets for libc++, libc++abi, libunwind tests, ABI list checks, generated-output checks, bootstrapping, Apple, Arm, Windows, MinGW, AIX, Android emulator, sanitizer, module, and feature-disabled configurations.

## Dependencies
Depends on bash, git, cmake, ninja, CC/CXX, cache files, platform tools, build-picolibc.sh, adb_run.py, Android vendor scripts, Apple xcrun, and LLVM monorepo layout.

## Integration Points
Invoked by Buildkite pipeline steps and local CI reproduction workflows. It is the central integration point for most libc++ CI validation.

## Risks
Large case logic is infrastructure-sensitive. clean removes BUILD_DIR. Some builders download external dependencies or require emulators/platform-specific tools. Generated-output check inspects git diff and untracked files.

## Test/Build Signals
Signals are grouped CI logs, Ninja test targets, test-results.xml artifacts, ABI list output, generated diff artifacts, and exit status per builder.
