# Research: sources/linux/arch/arm64/kernel/kuser32.S

## Purpose
Provides the fixed-address AArch32 kuser helper page used for compatibility with 32-bit userspace binaries.

## Important APIs/Data Structures
Defines `__kuser_cmpxchg64`, `__kuser_memory_barrier`, `__kuser_cmpxchg`, `__kuser_get_tls`, `__kuser_helper_start`, `__kuser_helper_end`, and `__kuser_helper_version` at their legacy fixed addresses.

## Control Flow
There is no kernel-side branching logic beyond the helper instruction streams themselves. The helpers implement atomic compare-exchange loops with `ldrex/strex` or `ldrexd/stlexd`, an `ish` barrier helper, and a TLS read via CP15.

## Dependencies
Consumed by the compat/AArch32 support path that maps this page into 32-bit tasks. The file depends on the documented kuser ABI layout and fixed offsets.

## Integration Points
It is mapped by the arm64 compat page-setup code so old 32-bit applications can continue using the historical Linux user-helper ABI without trapping into the kernel for these primitives.

## Risks
Because the ABI is fixed and user-visible, even tiny layout changes would break compatibility. The helpers intentionally live in `.rodata` and are raw instruction encodings, so maintenance is error-prone.

## Test/Build Signals
The helper version word and exact fixed addresses are the main build/runtime signals; there is no logging.
