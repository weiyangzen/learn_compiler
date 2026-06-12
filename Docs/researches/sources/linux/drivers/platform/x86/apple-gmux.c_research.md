# Research: sources/linux/drivers/platform/x86/apple-gmux.c

## Purpose

`apple-gmux.c` drives Apple's gmux controller used on Mac systems with switchable graphics. It provides backlight control, GPU display/DDC switching, discrete GPU power control through `vga_switcheroo`, interrupt handling through ACPI notifications/GPEs, and a debugfs register access interface.

## Important APIs/Data Structures

- `struct apple_gmux_data` holds I/O mapping, selected gmux access configuration, backlight device, vga_switcheroo state, ACPI interrupt state, and debugfs state.
- `struct apple_gmux_config` abstracts PIO, indexed I/O, and MMIO gmux variants through read/write function pointers and handler flags.
- `gmux_pio_*`, `gmux_index_*`, and `gmux_mmio_*` implement the three register access methods.
- `gmux_bl_ops` exposes brightness through the backlight subsystem.
- `gmux_handler_no_ddc` and `gmux_handler_ddc` expose switching and power callbacks to `vga_switcheroo`.
- `gmux_probe()` performs detection, resource acquisition, backlight registration, ACPI interrupt setup, vga_switcheroo registration, and debugfs setup.

## Control Flow

Probe is handled by a PNP driver matching `GMUX_ACPI_HID`. It rejects multiple instances, calls `apple_gmux_detect()` to classify the controller, assigns the appropriate config, requests I/O or MMIO resources, reads and logs the gmux version, optionally registers `gmux_backlight`, sets initial power and ACPI interrupt state, determines whether the external display path is switchable by scanning PCI devices for Thunderbolt, reads current switch state, registers a `vga_switcheroo` handler, and creates debugfs files.

Switch requests from `vga_switcheroo` update cached DDC/display/external owner fields and write them to gmux registers. Power requests for the discrete GPU write the discrete power register sequence and wait for an ACPI notification to complete when a GPE is available. Backlight reads and writes use the gmux brightness register. Suspend disables interrupts; resume re-enables interrupts, restores switch state, and reapplies discrete power-off state if needed.

## Dependencies

The file depends on PNP, ACPI, raw I/O or MMIO access, the Apple gmux public header, PCI bus enumeration, backlight core, ACPI video backlight selection, `vga_switcheroo`, debugfs, completions, and kernel delay helpers. The gmux detection helper and port constants come from `linux/apple-gmux.h`.

## Integration Points

Backlight integration exposes `gmux_backlight` when ACPI video selects Apple gmux as the backlight provider. GPU switching integrates through `vga_switcheroo_register_handler()` with flags that differ by gmux generation. ACPI integration uses the gmux device handle, `GMGP` for GPE lookup, notify handlers, and `GMSP` on MMIO gmux to prevent interrupt floods. Debug integration creates `/sys/kernel/debug/apple_gmux/selected_port` and `selected_port_data`.

## Risks

The file uses a single global `apple_gmux_data`, so only one gmux instance is supported. Hardware access paths have timing assumptions; indexed I/O uses polling loops with fixed retry counts, and MMIO waits can time out. Debugfs allows direct register reads and 1- or 4-byte writes, which is powerful and unsafe for casual use. Backlight max brightness is capped for old compatibility, and incorrect firmware-reported ranges may need special handling. Interrupt cleanup and resource release must exactly mirror probe paths because probe has many partial-failure exits.

## Test/Build Signals

Build coverage requires PNP, ACPI, backlight, PCI, debugfs, and `vga_switcheroo` configurations. Runtime signals include detection of a gmux version and type, correct resource request for I/O or MMIO, optional `gmux_backlight` registration, successful `vga_switcheroo` handler registration, working brightness updates, switch requests that update display/DDC ownership, and interrupt completion for discrete power changes. Suspend/resume tests should verify interrupt state and switch state restoration.
