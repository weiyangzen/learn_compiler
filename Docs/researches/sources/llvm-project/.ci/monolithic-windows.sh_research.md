# Research: sources/llvm-project/.ci/monolithic-windows.sh

## Purpose

This shell script configures and runs a monolithic LLVM premerge build on Windows runners using clang-cl, Ninja, and selected project/runtime test targets.

## Important APIs/Data Structures

Inputs are positional: `projects`, `targets`, `runtimes`, and `runtimes_targets`. The script sources `.ci/utils.sh`, builds optional `runtime_cmake_args` for `check-libclc`, sets `CC`, `CXX`, and `LD`, and passes a Windows-specific CMake option set.

## Control Flow

The script installs `.ci/all_requirements.txt`, sets clang-cl tool variables, configures CMake with Ninja and Windows-specific linker manifest-disabling flags, then runs project ninja targets if any. If runtime targets are present, it starts a runtimes log group and runs those targets with `-k 0`, teeing logs and copying `.ninja_log`.

## Dependencies

It depends on Bash in the Windows CI environment, CMake, Ninja, sccache, Python/pip, clang-cl at `C:/clang/clang-msvc/bin/clang-cl.exe`, and `link`. It inherits artifact/report/advisor behavior from `.ci/utils.sh`.

## Integration Points

It consumes `compute_projects.py` outputs for Windows. Test result XML and ninja logs are consumed by `.ci/utils.sh` at exit for GitHub summaries and premerge advisor integration. Comments in the file link manifest-disabling flags to known Windows CI reliability work.

## Risks

The script assumes fixed clang-cl paths and Windows linker behavior. It uses Bash syntax on Windows, so runner shell setup is part of the contract. `runtimes_targets` is consistently spelled that way in this script but differs from the Linux variable name, which can confuse shared callers. Windows platform exclusions in `compute_projects.py` must stay aligned with what this script can actually build.

## Test/Build Signals

Signals are successful dependency installation, CMake configure, project ninja logs in `ninja.log`, runtime logs in `ninja_runtimes.log`, generated JUnit XML under `${BUILD_DIR}`, and final GitHub/advisor reports emitted by `.ci/utils.sh`.
