# Research: sources/linux/drivers/gpu/nova-core/firmware/fwsec.rs

## Purpose
This file extracts, patches, signs, loads, and runs FWSEC firmware from the VBIOS. FWSEC is the Heavy Secure GSP Falcon firmware that creates the WPR2 region and copies/authenticates critical VBIOS/FRTS data as part of GSP startup.

## Important APIs and Data Structures
`FwsecCommand` selects FRTS or SB work. `Bcrt30Rsa3kSignature` wraps FWSEC RSA3K signatures. `FwsecFirmware` stores a Falcon microcode descriptor and signed firmware object. Internal structures parse the Falcon app interface and DMEM mapper command buffers: `FalconAppifHdrV1`, `FalconAppifV1`, `FalconAppifDmemmapperV3`, `ReadVbios`, `FrtsRegion`, and `FrtsCmd`.

## Control Flow
`FirmwareObject::new_fwsec()` reads the FWSEC descriptor and ucode from VBIOS, locates the app-interface table, finds the DMEMMAPPER app, patches its `init_cmd`, and fills FRTS command parameters when requested. `FwsecFirmware::new()` chooses and patches a signature based on descriptor signature versions and the GSP Falcon fuse version. `run()` resets the GSP Falcon, loads the firmware, boots it with mailbox 0 set to zero, and treats nonzero mailbox status as `EIO`.

## Dependencies
The module depends on VBIOS parsing, Falcon GSP engine support, firmware descriptor helpers, signature patching state, BAR0, kernel DMA-safe byte transmutation, and generated register/HAL fuse-version logic.

## Integration Points
`gsp/boot.rs` invokes FWSEC-FRTS before Booter and GSP firmware loading. For chipsets needing a bootloader, `fwsec/bootloader.rs` wraps `FwsecFirmware`; otherwise this file runs it directly.

## Risks
FWSEC modifies protected GPU memory setup; wrong FRTS address/size or command patching can prevent WPR2 creation. Signature bitmask selection assumes descriptor and fuse versions use compatible bit positions. The code uses packed firmware structs, so all access must remain byte-safe and bounded.

## Test/Build Signals
Signals include successful VBIOS FWSEC extraction, signature patch debug logs, zero FWSEC mailbox status, zero `NV_PBUS_SW_SCRATCH_0E_FRTS_ERR`, and WPR2 register bounds matching the requested FRTS start.
