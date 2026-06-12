# Research: sources/linux/drivers/ssb/driver_chipcommon_sflash.c

## Purpose
This file detects serial flash devices attached through ChipCommon and prepares a platform device describing the discovered flash window.

## Important APIs/Data Structures
`ssb_sflash_tbl_e` entries describe supported ST, SST, and Atmel serial flash IDs, block sizes, and block counts. `ssb_sflash_dev` is the platform device later registered by SSB core code. The main entry point is `ssb_sflash_init()`.

## Control Flow
`ssb_sflash_init()` switches on the ChipCommon flash type, issues vendor-specific flash control commands through `ssb_sflash_cmd()`, reads IDs from ChipCommon flash data registers, searches the appropriate support table, and fills `bus->mipscore.sflash`. It then sets the platform resource end address and platform data but leaves actual platform device registration for later SSB device registration.

## Dependencies
The file depends on ChipCommon flash control registers, SSB core data structures, and platform-device registration performed elsewhere. It is compiled when `CONFIG_SSB_SFLASH` is enabled.

## Integration Points
`driver_mipscore.c` calls `ssb_sflash_init()` when flash capabilities report ST or Atmel serial flash. `main.c` later registers `ssb_sflash_dev` after bus devices are attached, making the flash visible to the MTD side.

## Risks
Unsupported or unrecognized flash IDs return `-ENOTSUPP`, leaving serial flash unavailable. Command completion uses a fixed busy-loop timeout. Resource sizing relies entirely on static ID tables, so incorrect table data exposes the wrong flash size to higher layers.

## Test/Build Signals
Build with `CONFIG_SSB_DRIVER_MIPS` and `CONFIG_SSB_SFLASH`. Runtime validation should cover ST, SST, and Atmel flash IDs, unsupported flash handling, timeout logging, correct `ssb_sflash` size/block fields, and later platform-device registration by `main.c`.
