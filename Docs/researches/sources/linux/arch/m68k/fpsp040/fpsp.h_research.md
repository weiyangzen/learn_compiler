# Research: sources/linux/arch/m68k/fpsp040/fpsp.h
## Purpose
`fpsp.h` is the shared stack-frame and bitfield contract for the entire 68040 Floating Point Software Package. It defines where each handler stores saved integer/FPU registers, scratch temporaries, decoded operand tags, exception bytes, and fsave-frame fields relative to `a6`.

## Important APIs/Data Structures
The file is entirely `.set` definitions. Key layout groups are local storage (`LOCAL_SIZE`, `USER_DA`, `USER_FP0`, `USER_FPCR`, `USER_FPSR`, `FP_SCR1` through `FP_SCR6`), fsave overlays (`CU_SAVEPC`, `FPR_DIRTY_BITS`, `WBTEMP`, `FPSR_SHADOW`, `CMDREG1B`, `CMDREG3B`, `NMNEXC`, `NMCEXC`, `STAG`, `DTAG`, `E_BYTE`, `T_BYTE`, `FPTEMP`, `ETEMP`), exception-frame offsets (`EXC_SR`, `EXC_PC`, `EXC_VEC`, `EXC_EA`), and FPSR/FPCR bit numbers and masks (`ovfl_bit`, `unfl_mask`, `aiop_mask`, and many others). The opening comment block defines the canonical prologue/epilogue each handler must use.

## Control Flow
There is no executable control flow. The effective control flow contribution is indirect: every FPSP assembly routine uses these offsets to interpret the linked local frame, save areas, and transformed fsave frames. The comments also prescribe entry and exit sequencing for handlers, including when they branch to `fpsp_done` or to a real hardware exception path.

## Dependencies
This header has no imports; it is the dependency. All listed `.S` files include it either directly or conceptually rely on its offsets. Its definitions encode assumptions about Motorola 68040 exception-frame formats and internal FPSP save conventions.

## Integration Points
Every listed source file that manipulates `ETEMP`, `FPTEMP`, `CMDREG1B`, `USER_FPSR`, or exception flags integrates through this header. Linux-facing trap stubs in `skeleton.S`, dispatch code in `do_func.S`/`get_op.S`, and exception synthesis in `gen_except.S` all share this exact memory map.

## Risks
This file is a single point of failure. Any incorrect offset, bit number, or mask would corrupt handler state across the entire FPSP package. The comments document multiple frame sizes and aliasing tricks, so maintenance risk is high if code changes are made without preserving those structural assumptions.

## Test/Build Signals
The build signal is broad inclusion: the header is referenced throughout the FPSP sources. The file contains detailed stack diagrams, named aliases, and mask definitions that serve as the primary specification for handler interoperability. There are no executable tests here; correctness is inferred from successful assembly and from every consumer observing the same frame geometry.
