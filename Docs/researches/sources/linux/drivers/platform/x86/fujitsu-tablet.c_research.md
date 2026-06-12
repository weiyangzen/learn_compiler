# Research: sources/linux/drivers/platform/x86/fujitsu-tablet.c

## Purpose
This driver supports older Fujitsu tablet PC buttons, dock state, and tablet-mode switches using ACPI resources plus direct I/O port access.

## Important APIs/data structures
Global `fujitsu` state holds config, ACPI I/O base/length, IRQ, previous keymask, input device, and physical path. DMI tables select keymaps and quirks such as inverted tablet mode, inverted dock state, or forced tablet mode while undocked.

## Control flow
Module init applies DMI configuration and registers the ACPI platform driver. Probe walks `_CRS` resources to find IRQ and I/O port, sets ACPI names, creates an input device with configured keymap and switch capabilities, reserves the I/O region, resets the controller, and requests a shared IRQ. The interrupt handler verifies status, reports current dock/tablet state, reads keymask registers, reports changed key states, and acknowledges the controller. Resume resets the controller state.

## Dependencies
It depends on ACPI platform resources, DMI matching, x86 I/O port access (`inb`/`outb`), input subsystem, IRQ handling, and region reservation.

## Integration points
The input device reports model-specific tablet buttons plus `SW_DOCK` and `SW_TABLET_MODE` to user space.

## Risks
Direct I/O access requires accurate firmware resources. The final catch-all DMI entry provides defaults, so unsupported systems may still bind if ACPI ID matches. Quirk flags are essential for correct switch polarity.

## Test/build signals
Runtime signals include successful `_CRS` discovery, reserved I/O region, requested IRQ, initial state reporting after reset, and input events on hardware button presses.
