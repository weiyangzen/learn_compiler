# Research: sources/linux/drivers/firmware/google/gsmi.c

## Purpose
Implements Google's SMI firmware interface for event logging, config clearing, shutdown-reason logging, S0ix logging, and optional EFI variable access on supported x86 Google/coreboot systems.

## Important APIs/data structures
`gsmi_device` stores preallocated DMA32 buffers, SMI command port, lock, handshake type, and platform device. Packed parameter structs describe NVRAM, next-variable, and event-log commands. Optional `efivar_ops` implements a GSMI EFI variable backend.

## Control flow
Init validates the platform through DMI, ACPI FADT, and a reserved-command SMI probe. It registers a platform device, allocates DMA32 buffers, negotiates handshake type, creates `/sys/firmware/gsmi`, registers event/config sysfs files, optionally registers efivars, and installs reboot/die/panic notifiers. SMI calls serialize on `gsmi_dev.lock` and use inline assembly `outb` with CF, spin, or no handshake.

## Dependencies
Requires x86 ACPI/DMI, raw I/O port SMI triggering, DMA32 slab allocations, EFI if enabled, sysfs/kobjects, panic/reboot notifiers, and PM hooks.

## Integration points
Exposes `/sys/firmware/gsmi/append_to_eventlog`, `clear_eventlog`, and `clear_config`. Can register EFI variable operations through `efivars_register()`.

## Risks
SMI calls are firmware-sensitive and must use below-4GiB buffers. Panic notifier avoids taking an already-held spinlock. Firmware bugs drive handshake quirks and S0ix logging opt-out behavior.

## Test/build signals
Built with `CONFIG_GOOGLE_SMI`. Runtime signals include `gsmi version 1.0 loaded`, created sysfs files, successful SMI return-code translations, and optional efivar registration.
