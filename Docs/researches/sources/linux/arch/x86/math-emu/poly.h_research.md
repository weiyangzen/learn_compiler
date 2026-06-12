# Research: sources/linux/arch/x86/math-emu/poly.h

## Purpose
Defines the `Xsig` high-precision significand type and the helper interface used by the emulator's polynomial/transcendental routines.

## Important APIs/Data Structures
The central data structure is `typedef struct { unsigned long lsw, midw, msw; } Xsig;`. Important APIs include `polynomial_Xsig()`, `mul32_Xsig()`, `mul64_Xsig()`, `mul_Xsig_Xsig()`, `shr_Xsig()`, `round_Xsig()`, `norm_Xsig()`, `div_Xsig()`, and inline helpers `mul_32_32()`, `add_Xsig_Xsig()`, `add_two_Xsig()`, and `negate_Xsig()`.

## Control Flow
The header has no top-level runtime flow, but its inline helpers implement carry-aware multiword arithmetic that polynomial code uses directly. It also defines macros like `MK_XSIG` and `XSIG_LL` to bridge between 96-bit and 64-bit views of the same value.

## Dependencies
Relies on x86 inline assembly and the subsystem's 32-bit assumptions. The external arithmetic helpers declared here are implemented in assembly files such as `mul_Xsig.S` and `div_Xsig.S`.

## Integration Points
Consumed by polynomial source files and transcendental handlers. It is the mathematical substrate that lets `math-emu` carry extra precision beyond the basic `FPU_REG` format during approximation steps.

## Risks
The macros and inline assembly assume exact word ordering and aliasing behavior. Any portability or layout drift would invalidate the arithmetic silently, and the dual 64-bit/96-bit view macros are especially easy to misuse.

## Test/Build Signals
No standalone tests are present. The practical signal is successful linkage against the declared assembly helpers and stable numerical behavior in higher-level transcendental operations.
