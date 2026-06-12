# Research: sources/linux/arch/mips/include/asm/regdef.h

## Purpose
This header assigns symbolic names and numeric aliases to MIPS general-purpose registers for both C and assembly code, with ABI-dependent variations for O32, N32, and N64 calling conventions.

## Important APIs/Data Structures
Important definitions are the `GPR_*` numeric constants and, in assembler mode, the symbolic register names like `a0`, `t0`, `s0`, `gp`, `sp`, and `ra`. The header also defines ABI-specific aliases such as `ta0` through `ta3` and `jp` for PIC code.

## Control Flow
Behavior is entirely compile-time. `_MIPS_SIM` selects the ABI-specific register-role mapping, and `__ASSEMBLER__` chooses whether textual assembly aliases are emitted in addition to the numeric constants.

## Dependencies
The header depends on `asm/sgidefs.h` for `_MIPS_SIM` and ABI constants.

## Integration Points
Low-level assembly, trap handlers, suspend code, and handwritten ABI-aware routines use this header to stay readable and consistent with the active calling convention. C code can also use the `GPR_*` indexes when manipulating saved register arrays.

## Risks
The main risk is ABI confusion. O32 and N32/N64 treat argument and temporary registers differently, so using the wrong mapping in assembly would silently corrupt call frames or syscall argument handling.

## Test/Build Signals
Build signals are strong because assembly depending on these names will not assemble correctly if the mapping is wrong or missing. Runtime confidence comes from correct calling-convention behavior in low-level assembly paths.
