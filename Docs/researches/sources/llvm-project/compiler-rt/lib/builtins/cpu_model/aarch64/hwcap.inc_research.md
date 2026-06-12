# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/hwcap.inc

## Purpose
Defines AArch64 Linux/ELF hardware capability constants used by LSE atomic and FMV detection.

## Important APIs/Data Structures
The file is mostly `#define` constants for `AT_HWCAP`, `HWCAP_*`, `HWCAP2_*`, and `_IFUNC_ARG_HWCAP` access. These constants normalize platform headers for the rest of compiler-rt.

## Control Flow
No runtime control flow. Preprocessor definitions become available to including fragments.

## Dependencies
No includes; it fills gaps when platform headers do not expose needed constants.

## Integration Points
Included by AArch64 LSE and FMV platform fragments before mapping or testing hardware feature words.

## Risks
Incorrect numeric constants would corrupt every feature decision on affected platforms. Duplicate definitions must remain compatible with system headers.

## Test/Build Signals
Build tests should include old sysroot/header combinations. Runtime validation is indirect through AArch64 feature detection and LSE atomics enablement.
