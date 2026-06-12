# Research: sources/linux/drivers/ata/pata_parport/friq.c
## Purpose
This file implements the Freecom IQ ASIC-2 protocol used by several external CD-ROM and LS-120 style devices. It also carries adapter-specific power-management behavior because some target devices are battery powered.

## Important APIs/Data Structures
The critical pieces are the `CMD()` macro that emits the protocol's command preamble, the register and block accessors, `friq_test_proto()`, `friq_log_adapter()`, `friq_release_proto()`, and the `struct pi_protocol friq` object. The backend uses `pi->private` as a simple flag to remember whether it enabled device power-management state.

## Control Flow
Probe can call `friq_test_proto()` to power the drive on, validate ATA register echo, and confirm a fixed data pattern from the device. Once attached, `friq_log_adapter()` immediately disables the adapter's sleep timer, and `friq_release_proto()` powers the hardware off again when the protocol instance is released by the core.

## Dependencies
The backend depends on the shared `pata_parport` interfaces and raw port I/O helpers. It also depends on the core honoring the optional `release_proto` hook during teardown, because that callback is where the backend unwinds its power-management side effects.

## Integration Points
`module_pata_parport_driver(friq)` registers the backend with the core, and the explicit `test_proto` and `release_proto` hooks make this one of the protocol modules with richer lifecycle integration. The power-on sequence happens before normal libata probing, so the core sees an already-awake ATA target.

## Risks
Because power control is hidden inside probe, log, and release hooks instead of a dedicated runtime policy layer, behavior differs depending on whether the module is unloadable or built in. That means battery-related side effects are tied to module lifetime rather than device-open lifetime, which is functional but easy to misinterpret.

## Test/Build Signals
`friq_test_proto()` emits debug counters, and the attachment log reports the selected mode and delay. A successful detach should also invoke `friq_release_proto()`, making clean power-off on module removal an observable integration signal.
