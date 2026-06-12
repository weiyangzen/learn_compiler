# Research: sources/linux/drivers/media/pci/bt8xx/bttv-risc.c

## Purpose
Builds and manages Bt848/Bt878 RISC DMA programs for video and VBI capture, calculates capture geometry, hooks buffer programs into the main DMA loop, and starts/stops capture DMA.

## Important APIs/Data Structures
Public APIs include `bttv_risc_packed()`, `bttv_risc_init_main()`, `bttv_risc_hook()`, `bttv_set_dma()`, `bttv_buffer_risc()`, `bttv_buffer_risc_vbi()`, `bttv_buffer_activate_video()`, and `bttv_buffer_activate_vbi()`. Key structures are `struct btcx_riscmem`, `struct bttv_buffer`, `struct bttv_buffer_set`, and `struct bttv_geometry`. Main-loop slots such as `RISC_SLOT_O_VBI`, `RISC_SLOT_O_FIELD`, and `RISC_SLOT_LOOP` are defined in `bttvp.h`.

## Control Flow
Buffer preparation calls `bttv_buffer_risc()` or `bttv_buffer_risc_vbi()` to allocate RISC memory and emit packed, planar, raw, or VBI write programs over DMA scatterlists. Geometry helpers compute Bt848 scaling/crop register values from current norm, crop, field mode, and input type. `bttv_risc_init_main()` allocates a persistent page-sized loop with sync/jump slots for odd/even VBI and fields. Activation functions remove queued buffers, program geometry/color registers, and patch the main loop to jump through buffer RISC programs. `bttv_set_dma()` updates loop IRQ bits, timeout timer, capture-control bits, and RISC/FIFO enable state.

## Dependencies
Depends on PCI DMA, scatterlists from videobuf2 DMA-SG, `btcx-risc` memory helpers, Bt848 RISC opcodes/registers, V4L2 field semantics, and state initialized by `bttv-driver.c`.

## Integration Points
Video and VBI queue prepare paths call the RISC builders. The core IRQ handler calls activation helpers when switching buffers and relies on patched RISC IRQ flags to identify completed top, video, and VBI work. Suspend/resume and timeout paths use activation plus `bttv_set_dma()` to quiesce or restore DMA.

## Risks
RISC instruction sizing must cover worst-case scatterlist page splits; underestimation would corrupt DMA program memory. Field ordering and paired top/bottom buffer handling are subtle, especially for alternate and sequential fields. VBI activation rewrites video `VDELAY` to prevent overlap. The file contains duplicated local declarations in the shown source, which is a build-risk signal if not tolerated by the actual compiler context. DMA start/stop assumes callers hold the right locks around active buffer state.

## Test/Build Signals
Build requires `btcx-risc` helpers and Bt848 opcode definitions. Runtime signals include successful `bttv_risc_init_main()` allocation, no WARN_ON for RISC program size, stable streaming across packed/planar/raw formats and field modes, correct VBI/video coexistence, no IRQ timeout drops, and no `SCERR`/`OCERR` RISC diagnostics.
