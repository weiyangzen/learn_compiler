# Research: sources/linux/drivers/gpu/nova-core/firmware/booter.rs

## Purpose
This file parses and prepares SEC2 Booter firmware. Booter is a Heavy Secure firmware used to load and optionally unload GSP firmware during the GSP boot process.

## Important APIs and Data Structures
`BooterFirmware` stores secure/non-secure IMEM load targets, DMEM load target, BROM parameters, and signed firmware bytes. `BooterKind` selects `booter_load` or `booter_unload`. Internal parser structs include `HsHeaderV2`, `HsFirmwareV2`, `HsSignatureParams`, `HsLoadHeaderV2`, `HsLoadHeaderV2App`, and `BooterSignature`.

## Control Flow
`BooterFirmware::new()` requests the selected Booter file, parses the common binary header, parses the HS header and load header, finds the signature patch location and BROM parameters, copies the data payload into a mutable firmware object, chooses the proper signature based on Falcon fuse version, patches it, and derives load targets. Turing/GA100 use a non-secure IMEM target plus secure app target; GA102+ uses only the secure app target. Falcon loading later consumes the trait implementations.

## Dependencies
The module depends on SEC2 Falcon types, Falcon firmware/load traits, common firmware helpers, chipset ordering, BAR0, `FromBytes`, and numeric conversion helpers.

## Integration Points
`gsp/boot.rs` creates a loader Booter firmware after FWSEC-FRTS has established WPR2, then loads and runs it on the SEC2 Falcon with the WPR metadata DMA address in mailboxes.

## Risks
Signature selection depends on firmware metadata, `patch_sig_offset`, fuse version, and engine mask all agreeing. Header fields are firmware-provided offsets and sizes, so bounds checks and overflow handling are critical. Boot address differs between old and new chipset families; a wrong branch prevents SEC2 from starting the firmware.

## Test/Build Signals
Signals include successful parsing of `booter_load-570.144.bin`, BROM parameter programming, SEC2 Falcon load success, mailbox zero after Booter execution, and error logs for invalid fuse/signature combinations.
