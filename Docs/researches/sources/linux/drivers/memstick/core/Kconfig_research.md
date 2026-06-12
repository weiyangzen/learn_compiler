# Research: sources/linux/drivers/memstick/core/Kconfig

## Purpose
This Kconfig file defines MemoryStick core-layer options for unsafe resume behavior and block-device protocol drivers for MemoryStick PRO and legacy MemoryStick Standard cards.

## Important APIs and Data Structures
- `MEMSTICK_UNSAFE_RESUME` allows the MemoryStick layer to assume cards stayed inserted across suspend.
- `MSPRO_BLOCK` enables the MemoryStick Pro block device driver and depends on `BLOCK`.
- `MS_BLOCK` enables the legacy MemoryStick Standard block device driver and depends on `BLOCK`.
- Both block drivers imply `IOSCHED_BFQ`.

## Control Flow
This file contributes options under the top-level MemoryStick menu. Enabling the block-driver options selects object builds through the core Makefile. The unsafe resume option affects runtime behavior in MemoryStick core/driver code outside this Kconfig file.

## Dependencies
- Depends on the parent `MEMSTICK` menu including this file.
- Block drivers depend on the kernel block layer.
- BFQ I/O scheduler is implied for both block drivers.

## Integration Points
- `MSPRO_BLOCK` maps to `mspro_block.o` in `core/Makefile`.
- `MS_BLOCK` maps to `ms_block.o` in `core/Makefile`.
- `MEMSTICK_UNSAFE_RESUME` is a policy switch for suspend/resume assumptions in the MemoryStick subsystem.

## Risks
- `MEMSTICK_UNSAFE_RESUME` is explicitly dangerous because swapped/removed cards across suspend can corrupt data.
- `MS_BLOCK` help text warns that the legacy driver is new and not well tested.
- Selecting block drivers without matching host hardware gives build coverage but no runtime device.

## Test and Build Signals
- Kconfig checks should verify block-driver options are unavailable without `BLOCK`.
- Build signals are `mspro_block.o` and/or `ms_block.o` being selected when corresponding symbols are enabled.
- Resume testing is required before enabling unsafe resume in embedded systems.
