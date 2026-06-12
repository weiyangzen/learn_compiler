# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/lse_atomics/fuchsia.inc

## Purpose
Implements Fuchsia AArch64 LSE atomics detection through Zircon CPU feature queries.

## Important APIs/Data Structures
Sets `__aarch64_have_lse_atomics` after checking Zircon-reported AArch64 feature flags.

## Control Flow
The fragment calls Zircon feature APIs and maps the LSE/atomics capability to the hidden compiler-rt boolean.

## Dependencies
Depends on `zircon/features.h` and `zircon/syscalls.h`.

## Integration Points
Included by `aarch64.c` for Fuchsia targets and consumed by out-of-line atomics code.

## Risks
Feature query failures or enum drift must leave atomics disabled. False positives can crash code using LSE instructions.

## Test/Build Signals
Build with Fuchsia headers; runtime tests should compare on emulated and physical AArch64 configurations.
