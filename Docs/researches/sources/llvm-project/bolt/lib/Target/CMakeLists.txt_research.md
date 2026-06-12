# Research: sources/llvm-project/bolt/lib/Target/CMakeLists.txt

## Purpose
This CMake file is the dispatcher for BOLT target-specific libraries. It iterates over the configured BOLT target list and adds each target subdirectory.

## Important APIs/Data Structures
The only CMake input is `BOLT_TARGETS_TO_BUILD`, a list of target directory names. The file uses `foreach()` and `add_subdirectory()` to connect the selected target implementations to the build.

## Control Flow
For every target name in `BOLT_TARGETS_TO_BUILD`, CMake evaluates `add_subdirectory(${tgt})`. Each target subdirectory then defines its own link components, generated table dependencies, source files, and BOLT target library.

## Dependencies
This file depends on the parent BOLT CMake configuration to define `BOLT_TARGETS_TO_BUILD` and on matching subdirectories existing under `bolt/lib/Target`, such as `AArch64`, `RISCV`, and `X86`.

## Integration Points
It is the integration point between global target selection and per-architecture BOLT target libraries. Build configurations that include or exclude architectures do so by changing `BOLT_TARGETS_TO_BUILD`; this file translates that selection into actual subdirectory inclusion.

## Risks
An invalid target name in `BOLT_TARGETS_TO_BUILD` causes a CMake configure failure because the corresponding subdirectory will not exist. Since this file has no validation or filtering, target-selection correctness is delegated to higher-level configuration.

## Test/Build Signals
The main signal is CMake configure output: selected target subdirectories should be entered and their libraries should appear in generated build files. Matrix builds with different `BOLT_TARGETS_TO_BUILD` values validate that target inclusion is correctly controlled.
