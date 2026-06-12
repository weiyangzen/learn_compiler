# Research: sources/llvm-project/.ci/compute_projects.py

## Purpose

This script maps a list of modified LLVM monorepo paths to CMake project/runtime selections and ninja check targets for premerge CI. It keeps CI focused by testing directly affected projects, selected dependents, and platform-supported runtimes.

## Important APIs/Data Structures

The central public API is `get_env_variables(modified_files, platform)`. Configuration maps include `PROJECT_DEPENDENCIES`, `DEPENDENTS_TO_TEST`, `DEPENDENT_RUNTIMES_TO_BUILD`, `DEPENDENT_RUNTIMES_TO_TEST`, `DEPENDENT_RUNTIMES_TO_TEST_NEEDS_RECONFIG`, platform exclusions, `PROJECT_CHECK_TARGETS`, `RUNTIMES`, `META_PROJECTS`, `SKIP_BUILD_PROJECTS`, `SKIP_PROJECTS`, and `PROJECT_CHECK_TARGETS_OVERRIDE`. Helper functions compute modified projects, dependencies, project tests/builds, runtime tests/builds, and check-target strings.

## Control Flow

Modified file paths are converted to top-level projects plus any matching meta-projects such as `CIR`, `.ci`, `lit`, `libc-shared`, `docs`, or `gn`. Skipped meta-projects return no work. The script computes projects to test, runtimes to test, runtimes needing reconfiguration, runtimes to build, cross-compilation runtimes, project build dependencies, and check targets. It removes pseudo-projects from the build list, sets `enable_cir`, sorts outputs, and prints shell-style assignments when run as a script.

## Dependencies

Only Python standard-library modules are used: `collections.abc.Set`, `pathlib`, `platform`, and `sys`. The output values are designed for CMake and ninja consumers, especially `LLVM_ENABLE_PROJECTS`, `LLVM_ENABLE_RUNTIMES`, check targets, and `CLANG_ENABLE_CIR`.

## Integration Points

The generated variables feed `.ci/monolithic-linux.sh` and `.ci/monolithic-windows.sh` positional arguments. `.github/workflows/premerge.yaml` is treated as `.ci`, so changes to the workflow trigger broad CI coverage. Runtime target names align with `PROJECT_CHECK_TARGETS` and downstream lit/ninja behavior.

## Risks

The dependency and exclusion maps encode policy manually, so stale entries can under-test or over-test changes. Platform filtering can remove expensive or unsupported targets but also hides regressions on excluded platforms. Meta-project matching uses path-prefix tuples with `*`, so ordering and specificity matter. Cross-compilation runtimes such as `libclc` are intentionally excluded from `runtimes_to_build`, making target handling split between runtime build and check lists.

## Test/Build Signals

`compute_projects_test.py` covers Linux, Windows, and Darwin selections for LLVM, Clang, CIR, runtimes, `.ci`, workflow, third-party, lit, LLDB, and libc-shared paths. Build signal is the printed environment assignment set: non-empty project/runtime lists should lead to valid CMake configure arguments and ninja check targets in monolithic CI scripts.
