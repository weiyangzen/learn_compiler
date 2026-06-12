# Research: sources/linux/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.h

## Purpose
This header declares the shared state and geometry structures for the i.MX GPMI NAND driver. It centralizes resource handles, BCH and boot-ROM geometry, SoC capability descriptors, hardware timing state, DMA transfer bookkeeping, and SoC identification helpers.

## Important APIs/Data Structures
- `struct resources`: mapped GPMI/BCH registers, DMA channel range fields, and up to five clocks.
- `struct bch_geometry`: BCH layout description, including Galois-field length, ECC strength, page/chunk sizes, metadata, auxiliary buffer layout, block-mark bit location, and metadata ECC flag.
- `struct boot_rom_geometry`: boot search-area stride settings used by MX23 transcription support.
- `enum gpmi_type` and `struct gpmi_devdata`: SoC type, maximum BCH strength, delay threshold, clock list, and EDO timing support.
- `struct gpmi_nfc_hardware_timing`: pending/applied GPMI clock and timing register values.
- `struct gpmi_transfer` and `struct gpmi_nand_data`: DMA and full controller state used by `gpmi-nand.c`.
- `GPMI_IS_*` macros: runtime SoC feature checks based on devdata.

## Control Flow
The header has no executable control flow. It defines the objects populated during probe, attach, geometry setup, DMA execution, ECC operations, and PM resume in `gpmi-nand.c`.

## Dependencies
- Raw NAND declarations, platform device declarations, DMA mapping, and DMA engine types.
- SoC-specific decisions are made by `gpmi-nand.c` using the macros and `gpmi_devdata`.

## Integration Points
- Included by `gpmi-nand.c`, `gpmi-regs.h`, and `bch-regs.h` users that need SoC capability checks.
- `bch-regs.h` field macros rely on `GPMI_IS_MX6(x)` to choose register encodings.
- The NAND controller, ECC hooks, DMA callbacks, IRQ handler, and PM paths all share `struct gpmi_nand_data`.

## Risks
- Structure fields encode several hardware contracts; changing sizes or meanings can break DMA, BCH layout, and PM restoration.
- `DMA_CHANS` is eight but current acquisition uses only channel zero, so code assuming multiple active channels would need additional setup.
- The SoC helper macros dereference `devdata`, so callers must not use them before OF match data has been assigned.

## Test/Build Signals
- Compile coverage verifies all declarations match `gpmi-nand.c` users and local register macros.
- Runtime confidence comes from exercising multiple SoC devdata variants, BCH geometry allocation, DMA buffer management, and suspend/resume state restoration.
