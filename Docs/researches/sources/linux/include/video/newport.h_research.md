# Research: sources/linux/include/video/newport.h

## Purpose
`newport.h` defines SGI NEWPORT graphics hardware register layouts, draw/configuration bitfields, saved context format, VC2 and color-map helpers, busy-wait helpers, and DCB/XMAP/BT445 protocol constants.

## Important APIs/Data Structures
`npireg_t`, `npfreg_t`, and `union np_dcb` model volatile register access at word, halfword, and byte granularity. `struct newport_rexregs`, `struct newport_cregs`, and `struct newport_regs` describe the REX drawing and control register banks. `newport_ctx` is a saved software context snapshot for draw/config/DCB state. Inline helpers include `newport_vc2_set()`, `newport_vc2_get()`, `newport_cmap_setaddr()`, `newport_cmap_setrgb()`, `newport_wait()`, `newport_bfwait()`, `xmap9FIFOWait()`, and `xmap9SetModeReg()`. Macros cover draw modes, logic ops, DCB addressing/protocols, VC2 indexed registers/control bits, colormap registers, XMAP9 mode/fifo registers, and BT445 access.

## Control Flow
Drawing code programs REX set/go registers with draw mode, geometry, color, mask, and host-data values, then waits for graphics or bus-fifo idle using `newport_wait()` or `newport_bfwait()`. VC2 access writes DCB mode for index/data phases, then writes or reads `dcbdata0`. Colormap updates set the address, select the palette buffer, and stream RGB values. XMAP mode setup waits for FIFO room and chooses DCB timing based on clock frequency.

## Dependencies
The header is mostly self-contained but assumes standard C integer sizes and MMIO semantics. It has no Linux include dependencies in the shown source.

## Integration Points
It integrates with SGI Newport framebuffer/graphics code, mode timing via VC2, hardware color-map programming, cursor glyph/control through VC2, XMAP9 mode setup, and low-level DCB-attached devices such as BT445.

## Risks
The structs are exact hardware maps; padding and volatile access patterns must not be altered. Busy waits use a fixed `BUSY_TIMEOUT` and can fail if hardware remains busy longer than expected. DCB protocol timing changes with clock frequency in `xmap9SetModeReg()`, so incorrect `cfreq` can violate device timing. Byte/halfword lane choices depend on endian-aware register access.

## Test/Build Signals
Build signals are successful compilation of Newport code using the inline MMIO helpers. Runtime signals include successful waits without timeout, VC2 register readback matching writes, correct colormap updates, stable XMAP mode programming, and no drawing-engine busy stalls.
