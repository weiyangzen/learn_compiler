# Research: sources/linux/drivers/gpu/nova-core/firmware.rs

## Purpose
This file provides common firmware parsing, request, signature-patching, module-info, and ELF-section utilities for Nova Core firmware loaders.

## Important APIs and Data Structures
`FIRMWARE_VERSION` is `570.144`. `request_firmware()` builds paths like `nvidia/<chip>/gsp/<name>-<ver>.bin`. `FalconUCodeDescV2`, `FalconUCodeDescV3`, `FalconUCodeDesc`, and `FalconUCodeDescriptor` normalize Falcon microcode descriptors. `FirmwareObject<F, Unsigned/Signed>` encodes signature-patching state. `BinHdr` and `BinFirmware` parse common binary firmware headers. `ModInfoBuilder` emits firmware file names for all chipsets. The internal `elf` module extracts named ELF64 sections.

## Control Flow
Firmware loaders request a binary, parse `BinHdr`, extract payload and application headers, convert descriptors with `FromBytes`, patch signatures through `FirmwareObject::patch_signature()`, and transition to `Signed`. Descriptor methods produce IMEM/DMEM DMA load targets for Falcon loading. `ModInfoBuilder::create()` iterates all supported chipsets and adds required firmware names, conditionally adding `gen_bootloader` where FWSEC needs it.

## Dependencies
The module depends on kernel firmware APIs, `CString`, `FromBytes`, Falcon firmware/load target traits, chipset metadata, and numeric conversion helpers. ELF extraction uses kernel ELF bindings and C-string helpers.

## Integration Points
Submodules `booter`, `fwsec`, `gsp`, and `riscv` reuse these primitives. The kernel module metadata uses `ModInfoBuilder` to advertise firmware dependencies. Falcon loaders consume descriptor-generated load targets.

## Risks
Firmware parsing is bounds-sensitive; malformed offsets return `EINVAL`, but any missing check could corrupt signature or load data. `FirmwareObject::no_patch_signature()` must only be used intentionally for unsigned/development firmware. ELF section extraction is temporary and depends on section names remaining stable in the firmware packaging.

## Test/Build Signals
Signals include module firmware metadata containing every expected path, successful firmware requests for each chipset, descriptor parsing for V2/V3 images, correct signature patch offsets, and failure on bad magic, missing sections, or out-of-range payloads.
