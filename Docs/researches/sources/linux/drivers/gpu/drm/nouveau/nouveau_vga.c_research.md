# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_vga.c

## Purpose
Manages VGA legacy decode and vga_switcheroo integration for Nouveau devices, including hybrid graphics power transitions and DRM client hotplug notification after resume.

## Important APIs/data structures
Exports `nouveau_vga_init()` and `nouveau_vga_fini()`. Internal callbacks are `nouveau_vga_set_decode()` and `nouveau_switcheroo_set_state()`, registered through `vga_client_register()` and `vga_switcheroo_register_client()`.

## Control flow
Init registers VGA arbitration decode handling, then registers switcheroo callbacks when ACPI indicates switchable graphics. Decode writes chipset-specific MMIO registers to enable or restrict legacy VGA ranges. Switcheroo ON resumes the PCI device and posts a DRM hotplug event; OFF suspends unless Optimus/v1 DSM policy says to leave power control elsewhere.

## Dependencies
Depends on Linux VGA arbiter, vga_switcheroo, Nouveau ACPI helpers, Nouveau PM ops, NVIF register access, PCI driver data, and DRM client event helpers.

## Integration points
Used during Nouveau DRM device setup/teardown and hybrid GPU power switching. It touches `drm->client.device.object` for register writes and `drm->dev->switch_power_state` for switcheroo state.

## Risks
Incorrect chipset register selection can break VGA decode or legacy console handoff. Switcheroo OFF paths must avoid powering down Optimus/v1 DSM systems that are controlled by platform firmware. Resume hotplug event ordering matters for display detection.

## Test/build signals
Build requires `CONFIG_VGA_ARB` and switcheroo APIs. Runtime signals include successful boot console handoff, switcheroo state transitions, suspend/resume logs, and display hotplug after GPU reactivation.
