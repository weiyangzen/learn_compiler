# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/lse_atomics/getauxval.inc

## Purpose
Implements Linux AArch64 LSE atomics detection using `getauxval`.

## Important APIs/Data Structures
Sets `__aarch64_have_lse_atomics` by testing `HWCAP_ATOMICS` in the `AT_HWCAP` value.

## Control Flow
The fragment calls `getauxval`, masks the atomics bit, and stores the result in the hidden boolean.

## Dependencies
Depends on surrounding `<sys/auxv.h>` and `aarch64/hwcap.inc` definitions.

## Integration Points
Selected by `aarch64.c` for Linux AArch64 builds.

## Risks
Old libc headers or unusual loaders may affect auxv availability. The implementation must stay conservative on missing data.

## Test/Build Signals
Build on Linux sysroots and run feature tests on LSE and pre-LSE cores.
