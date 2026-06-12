# Research: sources/llvm-project/compiler-rt/test/profile/Inputs/instrprof-value-prof-visibility.c

## Purpose
Acts as a dynamic-loading helper for value-profile visibility checks, calling profile runtime hooks before and after loading a profiled shared object.

## Important APIs and data structures
Test symbols include `__llvm_profile_write_file`, `__llvm_profile_reset_counters`, `__llvm_profile_initialize_file`, `lprofMergeValueProfData`, `callee1`, `callee2`, `main`, `dlopen`. Runtime/library APIs referenced include `__llvm_profile_runtime`, `__llvm_profile_write_file`, `__llvm_profile_reset_counters`, `__llvm_profile_initialize_file`, `__llvm_profile_data`, `lprofMergeValueProfData`, `dlopen`, `open`, `dlsym`, `dlclose`. Includes/imports visible in the file: `stdio.h`, `stdlib.h`, `string.h`, `dlfcn.h`. Named structs/classes in the fixture include `__llvm_profile_data`, `ValueProfData`.

## Control flow
Because this is an input/helper, control starts when another test compiles or loads it; local execution is driven by its exported functions and `main` if linked as a program. At runtime, `main` is the entry point and dispatches into the helper functions listed above to create profile counters, coverage regions, or expected failures. Process or dynamic-loader calls are part of the scenario, so profile flushing and file ownership depend on child/process or shared-object lifetime.

## Dependencies
C/C++ headers: `stdio.h`, `stdlib.h`, `string.h`, `dlfcn.h`.

## Integration points
This is an input fixture, so integration happens when sibling driver tests compile, link, or load it rather than by direct lit execution in this file. Shared-library loading/linking is part of the contract, so exported symbols and loader search paths are integration points.

## Risks
Merge scenarios can hide regressions if profile filenames collide unexpectedly or if stale raw profiles remain in the temporary directory.

## Test/build signals
Build/test signals are indirect: the file succeeds when the driver tests that include it can compile/link/load it and their FileCheck expectations still match.
