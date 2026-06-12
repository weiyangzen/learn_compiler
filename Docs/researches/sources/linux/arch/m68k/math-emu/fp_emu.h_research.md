# Research: sources/linux/arch/m68k/math-emu/fp_emu.h

## Purpose
This header provides the shared low-level interface for the m68k floating-point emulator, covering both C and assembly consumers.

## Important APIs/Data Structures
In C mode it defines core predicates and helpers such as `IS_INF`, `IS_ZERO`, `fp_set_sr`, `fp_set_quotient`, `fp_normalize_ext`, `fp_copy_ext`, `fp_monadic_check`, `fp_dyadic_check`, `fp_set_nan`, `fp_set_ovrflw`, `fp_conv_ext2long`, and `fp_conv_long2ext`, plus extern declarations for `fp_QNaN` and `fp_Inf`. In assembly mode it defines `fp_set_sr`, `fp_clr_sr`, and `fp_tst_sr` macros that manipulate the emulated FPSR bits relative to `FPDATA`.

## Control Flow
The header does not own execution flow itself, but it shapes almost every operation in the emulator. The C macros normalize operands before arithmetic, short-circuit on NaN paths, and invoke assembly helpers via inline `jsr` sequences. The assembly macros are then used inside `fp_util.S` and other `.S` files to accumulate exception bits and inspect condition status.

## Dependencies
Dependencies are `<asm/math-emu.h>` for `struct fp_ext`, `FPDATA`, and bit definitions, plus `<asm/asm-offsets.h>` when included from assembly. The inline helper macros assume the named assembly routines in `fp_util.S` exist with the exact calling convention shown.

## Integration Points
Every emulator file includes this header directly or indirectly. It is the contract between the assembly decode/finalization code and the C arithmetic kernels, and it centralizes how exception state is reflected into the emulated FPSR.

## Risks
The macros hide nontrivial behavior, including inline assembly calls and early `return` statements, so misuse can easily change control flow unexpectedly. The `fp_conv_long2ext` macro appears to invoke `fp_conv_ext2long` in inline assembly, which is a naming oddity that must stay aligned with the implementation expectations. Because this header spans C and assembly, offset or bit-definition drift would corrupt the whole emulator.

## Test/Build Signals
Build signal: all emulator C and assembly files compile with consistent `FPDATA`, `struct fp_ext`, and bit-offset definitions. Runtime signals are indirect but broad, since every arithmetic, conversion, and finalization path depends on these helpers.
