# Research: sources/linux/drivers/gpu/nova-core/firmware/fwsec/bootloader.rs

## Purpose
This file supports the generic FWSEC bootloader required on older chipsets. The bootloader is PIO-loaded into the GSP Falcon and then performs DMA loading of the actual FWSEC firmware.

## Important APIs and Data Structures
`BootloaderDesc` parses bootloader metadata. `BootloaderDmemDescV2` is the DMEM descriptor consumed by the bootloader, containing DMA context, code/data DMA bases, secure/non-secure code offsets and sizes, entry point, and arguments. `FwsecFirmwareWithBl` wraps FWSEC firmware, coherent DMA source memory, bootloader code, DMEM descriptor, BROM parameters, IMEM destination, and start tag.

## Control Flow
`FwsecFirmwareWithBl::new()` requests `gen_bootloader`, parses headers, copies and 256-byte-aligns bootloader code, constructs a coherent mirror of the FWSEC firmware for bootloader DMA, validates FWSEC load targets, fills `BootloaderDmemDescV2`, and computes the bootloader IMEM placement below 64 KiB. `run()` resets the GSP Falcon, PIO-loads the bootloader, configures the bootloader DMA index, boots it, and checks mailbox status.

## Dependencies
The module depends on common firmware request/header parsing, `FwsecFirmware`, Falcon PIO/Firmware traits, coherent DMA, alignment helpers, GSP engine registers, BAR0, and chipset firmware naming.

## Integration Points
`gsp/boot.rs` uses this wrapper when `Chipset::needs_fwsec_bootloader()` is true. Generic Falcon PIO loading treats `FwsecFirmwareWithBl` as a `FalconPioLoadable` and `FalconFirmware` targeting GSP.

## Risks
The bootloader expects the source object to mirror destination IMEM layout; padding math must be correct. It only supports FWSEC DMEM destination offset zero. IMEM placement below 64 KiB can underflow if bootloader code grows unexpectedly. DMA context index and FBIF configuration must match hardware expectations.

## Test/Build Signals
Signals include successful request of `gen_bootloader`, PIO load of bootloader code/DMEM descriptor, no FWSEC mailbox error after bootloader run, and successful WPR2 creation on Turing/GA100-style paths.
