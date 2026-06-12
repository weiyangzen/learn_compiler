# Research: sources/llvm-project/.ci/monolithic-linux.sh

## Purpose

This shell script configures and runs a monolithic LLVM premerge build on Linux, then executes selected project and runtime test targets. It accepts computed project/runtime selections and check targets as positional inputs.

## Important APIs/Data Structures

Inputs are positional: `projects`, `targets`, `runtimes`, `runtime_targets`, `runtime_targets_needs_reconfig`, and `enable_cir`. It defines `INSTALL_DIR`, exports `CLANG_CRASH_DIAGNOSTICS_DIR`, builds `lit_args`, and conditionally appends `runtime_cmake_args` for `libclc` cross-compilation. It uses `start-group` from `.ci/utils.sh` for grouped logs.

## Control Flow

After sourcing `.ci/utils.sh`, the script prepares artifacts and crash reproducer directories, configures CMake with Ninja and many LLVM/Clang/LLDB/runtime options, then runs ninja for project targets if present. It separately runs runtime targets if present. If runtimes requiring reconfiguration are requested, it reconfigures libc++/libc++abi tests for C++26, runs those targets, reconfigures for clang modules, and runs the targets again.

## Dependencies

The script depends on Bash, CMake, Ninja, sccache, a usable compiler toolchain, `llvm-symbolizer`, `realpath`, and `.ci/utils.sh`. It expects `MONOREPO_ROOT` and `BUILD_DIR` from utils or environment. Python dependencies are installed by utils before this script reaches CMake.

## Integration Points

It consumes outputs from `compute_projects.py` through workflow/script arguments. Generated logs and `.ninja_log` files are copied or captured for `.ci/utils.sh` exit-trap report generation and advisor upload. Lit writes XML to `${BUILD_DIR}/test-results.xml` with unique output file names.

## Risks

Targets are expanded unquoted intentionally as separate ninja targets; malformed target strings can alter invocation shape. The script deletes `${BUILD_DIR}` through `.ci/utils.sh` before configuring, so callers must set it carefully. A typo copies `ninja_runtimes_needs_reconig.ninja_log` for the first reconfigured runtime run, which may affect artifact naming consistency. Broad monolithic configuration is expensive and can hide which project caused failures.

## Test/Build Signals

Primary signals are successful CMake configure, successful `ninja -C "${BUILD_DIR}" -k 0 ${targets}`, generated `test-results.*.xml`, `ninja*.log`, `.ninja_log` artifacts, and CI summaries from the utils exit trap. Runtime reconfiguration paths provide additional signals for libc++ C++26 and clang modules modes.
