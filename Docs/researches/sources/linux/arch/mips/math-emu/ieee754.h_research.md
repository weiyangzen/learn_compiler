# Research: sources/linux/arch/mips/math-emu/ieee754.h

## Purpose
This header is the public contract for the MIPS software IEEE754 engine, defining floating-point layouts, exported arithmetic entry points, exception bits, and CSR access helpers.

## Important APIs/Data Structures
Key data structures are `union ieee754sp`, `union ieee754dp`, and `struct _ieee754_csr`, which overlays the emulated FCR31 in `current->thread.fpu.fcr31`. It also declares the full single- and double-precision arithmetic API, comparison op masks, special-value access macros, and integer indefinite/overflow helpers.

## Control Flow
There is no runtime control flow beyond a handful of inline CSR readers/writers such as `ieee754_getrm()`, `ieee754_getcx()`, and `ieee754_clrsx()`. The header mainly standardizes how every implementation file reads and updates per-thread floating-point state.

## Dependencies
This header depends on MIPS bitfield/endian helpers and on Linux task/thread definitions because the emulated CSR is read and written through `current->thread.fpu.fcr31`. Visible compile-time dependencies include `<linux/compiler.h>`, `<asm/byteorder.h>`, `<linux/kernel.h>`, `<linux/types.h>`, `<linux/sched.h>`, `<asm/bitfield.h>`.

## Integration Points
All math-emulation C files include this header either directly or through the precision-specific internal headers, and the exported declarations align with the CP1 emulation layer that decodes MIPS FP instructions into software helper calls.

## Risks
The most fragile areas are bitfield layout and the direct aliasing of the CSR onto thread state. Endianness mistakes, field-width drift, or mismatches with real FCR31 semantics would break every exception flag and rounding-mode decision in the subsystem.

## Test/Build Signals
Build signals are successful compilation of every math-emu source file and correct link resolution of the special-value arrays declared here. Runtime signals are coherent exception flags, rounding modes, and special results across the full FP emulator.
