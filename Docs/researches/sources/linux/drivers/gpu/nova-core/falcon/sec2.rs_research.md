# Research: sources/linux/drivers/gpu/nova-core/falcon/sec2.rs

## Purpose
This file defines the SEC2 Falcon engine identity used to run secure Booter firmware during GSP startup.

## Important APIs and Data Structures
`struct Sec2(())` is an uninstantiable marker implementing `RegisterBase<PFalconBase>`, `RegisterBase<PFalcon2Base>`, and `FalconEngine`. Its PFALCON base is `0x00840000` and PFALCON2 base is `0x00841000`.

## Control Flow
The file contains no runtime logic. It provides compile-time register base constants used by the generic `Falcon<Sec2>` operations.

## Dependencies
It depends on kernel register-base traits and generic Falcon marker traits.

## Integration Points
`Gpu::new()` creates a `Falcon<Sec2>`. `gsp/boot.rs` loads and runs `BooterFirmware` on SEC2 to install and start the GSP firmware.

## Risks
Incorrect base constants would corrupt SEC2 MMIO access and likely break GSP boot. Because the marker type is intentionally uninstantiable, all behavior comes from generic Falcon methods and chipset HALs.

## Test/Build Signals
Build signals validate typed register addressing. Runtime signals include SEC2 reset, Booter firmware load, and zero mailbox status after Booter execution.
