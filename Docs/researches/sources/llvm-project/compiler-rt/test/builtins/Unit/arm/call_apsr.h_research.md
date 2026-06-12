# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/arm/call_apsr.h

## Purpose
This ARM helper header provides utilities for tests that need to call a floating-point comparison helper and inspect the resulting APSR condition flags.

## Important APIs/Data Structures
`union cpsr` overlays a raw 32-bit APSR/CPSR value with bitfields for `n`, `z`, `c`, and `v`. The bitfield order is selected by `__BYTE_ORDER__` so named flags map to the high four condition bits on both little-endian and big-endian targets. `call_apsr_f()` and `call_apsr_d()` are static noinline AAPCS helpers for float and double callbacks.

## Control Flow
Each `call_apsr_*` function receives two operands and a function pointer using `pcs("aapcs")`. It calls the function, executes inline assembly `mrs %0, apsr` to read the status register into a local `uint32_t`, and returns that raw value to the caller.

## Dependencies
The header expects `uint32_t` to be available from the including translation unit. It depends on ARM inline assembly, the `pcs("aapcs")` function attribute, and compiler support for reading `apsr`.

## Integration Points
Tests include this header when validating ARM floating-point helper side effects on condition flags. The function pointer ABI annotations are important integration points because the callee under test is expected to use AAPCS.

## Risks
The header is ARM-specific and will not compile on targets without APSR or `pcs("aapcs")` support. Bitfield layout is compiler-defined, so the endian split reduces but does not eliminate representation assumptions. It also relies on the called function preserving observable APSR state until the `mrs`.

## Test/Build Signals
There are no lit directives in this header. Build success requires a target/compiler accepting the attributes and inline assembly; runtime tests consume the returned APSR value and interpret it through `union cpsr`.
