# Research: sources/linux/drivers/gpu/vga/vga_switcheroo.c

## Purpose

This file implements the VGA switcheroo subsystem for hybrid graphics laptops. It coordinates registered GPU clients, optional audio clients, and a platform mux/power handler to switch display routing, manage manual power control, support delayed switches, and integrate runtime PM power-domain hooks.

## Important APIs/Data Structures

- `struct vga_switcheroo_client` tracks a PCI client, framebuffer, power state, callbacks, switcheroo ID, active status, runtime-PM ownership, and optional bound VGA device for audio.
- `struct vgasr_priv` is the singleton subsystem state containing client lists, handler, debugfs root, mux lock, and delayed-switch state.
- Public registration APIs include `vga_switcheroo_register_handler()`, `vga_switcheroo_unregister_handler()`, `vga_switcheroo_register_client()`, `vga_switcheroo_register_audio_client()`, and `vga_switcheroo_unregister_client()`.
- Runtime APIs include `vga_switcheroo_get_client_state()`, `vga_switcheroo_client_fb_set()`, `vga_switcheroo_lock_ddc()`, `vga_switcheroo_unlock_ddc()`, and `vga_switcheroo_process_delayed_switch()`.
- Power-domain helpers are `vga_switcheroo_init_domain_pm_ops()` and `vga_switcheroo_fini_domain_pm_ops()`.
- Debugfs exposes `vgaswitcheroo/switch` for status and commands.

## Control Flow

- The subsystem becomes active when two VGA clients and a handler have registered.
- Enabling calls the handler's optional `init()`, resolves unknown GPU/audio IDs through `get_client_id()`, notifies audio clients, and creates debugfs.
- Debugfs writes handle `OFF`, `ON`, immediate switch commands, delayed switch commands, and mux-only commands.
- A normal switch runs stage 1 to power on the target and set the default VGA device, then stage 2 to deactivate the old client, remap fbcon, call the mux handler, reprobe if needed, power off the old GPU, update audio state, and mark the new client active.
- Delayed switching stores the target after stage 1 and completes stage 2 when clients later report they can switch.
- Runtime suspend wraps the bus suspend, optionally switches the mux to integrated graphics, sets the PCI bus D3cold, and asks the handler to power off the GPU; resume reverses power before bus resume.

## Dependencies

- Linux PCI, ACPI/platform mux handlers, runtime PM, power domains, framebuffer console, debugfs, seq_file, VGA arbitration, and Apple gmux detection.
- Client and handler callback types from `<linux/vga_switcheroo.h>`.
- Global locking uses `vgasr_mutex` plus `mux_hw_lock` for physical mux/DDC operations.

## Integration Points

- DRM GPU drivers register VGA clients and provide callbacks for power, switch readiness, and optional reprobe.
- HDA audio drivers can register audio clients bound to a GPU.
- Platform mux drivers register the handler that performs actual mux, DDC, and power operations.
- Userspace can inspect and command switching through debugfs.
- Runtime-PM capable GPU drivers can install switcheroo domain PM ops when platform power control is separate.

## Risks

- The implementation is singleton, so systems with multiple independent muxes are not represented.
- Correctness depends on clients' `can_switch()` callbacks preventing switches while device files are busy.
- Debugfs command parsing uses prefix checks on a bounded buffer and leaves unknown commands as no-ops returning the write count.
- DDC locking requires every caller to call unlock even after lock errors; misuse can leave `mux_hw_lock` held.
- Manual power commands intentionally skip clients with driver runtime power control, which can surprise users expecting `ON`/`OFF` to force power.

## Test/Build Signals

- Builds with `CONFIG_VGA_SWITCHEROO` validate exported API and platform dependencies.
- Runtime logs "enabled" and "disabled" when client/handler registration crosses readiness thresholds.
- Debugfs `vgaswitcheroo/switch` output should list clients, active marker, dynamic/manual power state, and PCI names.
- Integration testing requires muxed hardware or a handler test double to validate immediate, delayed, mux-only, DDC, and runtime-PM paths.
