# Research: sources/linux/drivers/net/can/softing/softing_cs.c

## Purpose
This file is the PCMCIA wrapper for Softing, Vector, and EDIC CAN cards. It matches PCMCIA manufacturer/card IDs, configures PCMCIA memory/IRQ resources, and creates a `softing` platform device with card-specific firmware and timing data.

## Important APIs/data structures
`softingcs_platform_data[]` enumerates supported cards, generation, bus count, clocking limits, DPRAM size, boot/load/app firmware files, and reset/IRQ callbacks. `softingcs_ids[]` is the PCMCIA match table. Reset and IRQ callbacks write PCMCIA configuration bytes.

## Control flow
Probe finds matching platform data, loops PCMCIA configuration to request an I/O memory window, enables the PCMCIA device, allocates a platform-device-plus-resource wrapper, fills memory and IRQ resources, assigns a unique id, and registers the platform device named `softing`. Remove unregisters the platform device and disables the PCMCIA device.

## Dependencies
It depends on PCMCIA core APIs, platform device APIs, dynamic allocation, spinlocks, and `softing_platform.h`. Firmware names use the `softing-4.6/` directory prefix.

## Integration points
The created platform device is consumed by `softing_main.c`. The `softing_platform_data` callbacks let the generic driver reset the PCMCIA card and enable or disable card-side interrupts without knowing PCMCIA details.

## Risks
The probe path has several resource-transfer steps; failure unwinding must keep `pcmcia->priv` consistent and avoid leaking the allocated platform wrapper. Generation-specific memory window flags must match hardware width and timing. The index counter is monotonic and not decremented on removal, so ids are unique over module lifetime rather than reused.

## Test/build signals
Build requires PCMCIA and generic Softing support. Runtime signals are PCMCIA ID match, memory window request success, platform device creation log, generic Softing firmware boot, and registered CAN interfaces.
