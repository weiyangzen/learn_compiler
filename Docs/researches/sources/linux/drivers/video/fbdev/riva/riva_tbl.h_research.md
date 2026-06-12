# Research: sources/linux/drivers/video/fbdev/riva/riva_tbl.h

## Purpose
`riva_tbl.h` is a fixed-register initialization data header for RIVA hardware. It contains static address/value tables used by `riva_hw.c` to initialize common PMC/PTIMER/FIFO state and architecture-specific PFIFO, PGRAPH, PRAMIN, and bpp-specific graphics object state for NV3, NV4, and NV10-family chips.

## Important APIs/Data Structures
The important data structures are the many `static unsigned <name>[][2]` tables. Common tables include `RivaTablePMC`, `RivaTablePTIMER`, and `RivaTableFIFO`. Architecture tables include `nv3TablePFIFO`, `nv3TablePGRAPH`, `nv3TablePRAMIN`, `nv4TablePFIFO`, `nv4TablePGRAPH`, `nv4TablePRAMIN`, `nv10TablePFIFO`, `nv10TablePGRAPH`, `nv10tri05TablePGRAPH`, and `nv10TablePRAMIN`. Bpp overlays include `_8BPP`, `_15BPP`, `_16BPP`, and `_32BPP` variants where supported.

## Control Flow
The file has no functions. Runtime behavior comes from `riva_hw.c` macros such as `LOAD_FIXED_STATE()` and `LOAD_FIXED_STATE_8BPP()`, which iterate over these tables and write each pair to the target MMIO block. `LoadStateExt()` chooses which tables to apply based on architecture and requested bpp, and `UpdateFifoState()` applies FIFO/triangle state after the base mode is loaded.

## Dependencies
This header depends on inclusion by `riva_hw.c`; table names are deliberately coupled to the `LOAD_FIXED_STATE(tbl, dev)` macro's token concatenation. Some table values differ under `__BIG_ENDIAN`, so build configuration changes the generated initialization stream. The register offsets and object handles are hardware-specific constants with no local symbolic validation.

## Integration Points
`riva_hw.c` uses the tables during every mode load, so they are part of the core display bring-up path. The tables seed PRAMIN graphics objects that `fbdev.c` later uses indirectly through FIFO methods for ROPs, patterns, clipping, bitmap expansion, blits, and 3D/surface setup. Architecture-specific bpp overlays align PGRAPH/PRAMIN formats with the framebuffer visual selected by `rivafb_check_var()`.

## Risks
Because this file is pure magic-number hardware state, changes are hard to review without chip documentation or real hardware. Table length is inferred with `sizeof(table)/8`, which assumes each entry remains two `unsigned` values of four bytes. A bad value can break mode setting globally for an architecture or only for one bpp. Big-endian conditional constants require separate coverage.

## Test/Build Signals
Build signal is successful inclusion from `riva_hw.c` with all table names matching macro expectations. Runtime signals are successful mode loads on NV3, NV4, and NV10-family hardware at 8, 15, 16, and 32 bpp, with accelerated operations working after the PRAMIN/FIFO objects are initialized.
