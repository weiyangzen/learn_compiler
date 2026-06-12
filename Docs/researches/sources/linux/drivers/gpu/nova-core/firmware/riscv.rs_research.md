# Research: sources/linux/drivers/gpu/nova-core/firmware/riscv.rs

## Purpose
This file parses firmware images designed to run on a RISC-V core, specifically the GSP bootloader monitor image used during GSP startup.

## Important APIs and Data Structures
`RmRiscvUCodeDesc` mirrors the firmware descriptor with offsets and sizes for bootloader, params, RISC-V ELF, manifest, monitor data, monitor code, and app version. `RiscvFirmware` stores code/data/manifest offsets, app version, and a coherent DMA copy of the firmware payload.

## Control Flow
`RiscvFirmware::new()` parses the common `BinFirmware` header, reads the RISC-V descriptor at `header_offset`, extracts the data payload range from the original firmware bytes, maps it coherently for the device, and returns offsets from the descriptor for later WPR metadata construction.

## Dependencies
The module depends on kernel firmware, coherent DMA allocation, common binary firmware parsing, `FromBytes`, and numeric conversion helpers.

## Integration Points
`firmware/gsp.rs` parses the `bootloader` firmware with this type. `gsp/fw.rs` writes its DMA handle, size, code offset, data offset, manifest offset, and app version into `GspFwWprMeta` and Falcon OS version programming.

## Risks
Descriptor offsets are trusted only after bounds checks around the descriptor and payload; individual code/data/manifest offsets are not independently validated here. Firmware version changes could alter descriptor layout or semantics.

## Test/Build Signals
Signals include successful parsing of `bootloader-570.144.bin`, coherent payload allocation, sensible nonzero app version, and successful downstream GSP bootloader execution.
