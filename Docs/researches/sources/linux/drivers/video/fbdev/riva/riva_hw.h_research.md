# Research: sources/linux/drivers/video/fbdev/riva/riva_hw.h

## Purpose
`riva_hw.h` defines the low-level hardware contract shared by `fbdev.c`, `nv_driver.c`, and `riva_hw.c`. It provides fixed-width typedefs, raw MMIO helpers, architecture constants, FIFO method-object layouts, the virtualized `RIVA_HW_INST` interface, the saved/programmed `RIVA_HW_STATE`, and the FIFO-free polling macro used by acceleration paths.

## Important APIs/Data Structures
`RIVA_HW_INST` is the central hardware instance: it stores architecture/chip metadata, memory and clock limits, MMIO block pointers, current state, function pointers (`Busy`, `LoadStateExt`, `UnloadStateExt`, `SetStartAddress`, `SetSurfaces2D`, `SetSurfaces3D`, `ShowHideCursor`, `LockUnlock`), and FIFO object pointers (`Rop`, `Patt`, `Clip`, `Pixmap`, `Blt`, `Bitmap`, `Line`, `Tri03`, `Tri05`). `RIVA_HW_STATE` stores mode-dependent extended registers including bpp, dimensions, arbitration, PLLs, flat-panel scaling, dual-head ownership, cursor, offsets, and pitches. FIFO structs such as `RivaRop`, `RivaPattern`, `RivaScreenBlt`, and `RivaBitmap` model hardware method layouts.

## Control Flow
The header has no standalone runtime flow, but it defines how callers interact with the hardware layer. `RivaGetConfig()` initializes a `RIVA_HW_INST`; `CalcStateExt()` fills a `RIVA_HW_STATE`; `LoadStateExt()` and `UnloadStateExt()` are then called through function pointers. The `RIVA_FIFO_FREE()` macro actively loops until the selected FIFO object's free count is sufficient, updates `FifoFreeCount`, and lets callers issue MMIO method writes.

## Dependencies
This header depends on `<asm/io.h>` for `readb`, `writeb`, and raw read/write helpers, and on `struct pci_dev` being available to callers of `CalcStateExt()` and `RivaGetConfig()`. It is included by `rivafb.h`, which makes these low-level details visible to the fbdev driver private state.

## Integration Points
`fbdev.c` uses the FIFO object layouts for accelerated fill, copy, imageblit, cursor, and sync operations. `nv_driver.c` populates MMIO base pointers inside `RIVA_HW_INST` before calling `RivaGetConfig()`. `riva_hw.c` owns the implementation behind the prototypes and function pointer assignments. The architecture constants (`NV_ARCH_03`, `NV_ARCH_04`, `NV_ARCH_10`, and others) are shared across all RIVA files for feature selection.

## Risks
The FIFO structs encode hardware ABI offsets using reserved arrays and endian-specific fields; layout drift would break MMIO writes. `RIVA_FIFO_FREE()` is a busy-wait loop with no timeout, so a wedged FIFO can hang the caller. The header redefines `NULL` if absent and uses legacy typedefs and `Bool`, which can conflict with modern kernel style. Raw MMIO access helpers bypass higher-level ordering except where callers add barriers.

## Test/Build Signals
Build signal is successful compilation of all RIVA translation units with correct struct layout under both endian modes. Runtime signals include reliable FIFO-free polling, correct accelerated operations, and mode state save/load behavior through function pointers populated by `RivaGetConfig()`.
