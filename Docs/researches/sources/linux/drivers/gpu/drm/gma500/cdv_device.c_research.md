# Research: sources/linux/drivers/gpu/drm/gma500/cdv_device.c

## Purpose
This file defines Cedarview-specific GMA3600/GMA3650 chipset operations: output initialization, backlight PWM handling, power management, hotplug processing, display register save/restore, properties, register maps, and the exported `cdv_chip_ops`.

## Important APIs/Data Structures
The key exported object is `const struct psb_ops cdv_chip_ops`. Important local routines include `cdv_output_init()`, `cdv_init_pm()`, `cdv_save_display_registers()`, `cdv_restore_display_registers()`, `cdv_hotplug_event()`, `cdv_hotplug_enable()`, `cdv_power_down()`, `cdv_power_up()`, and the Cedarview backlight callbacks. `cdv_regmap[2]` maps pipe A/B logical offsets to hardware registers.

## Control Flow
Chip setup initializes hotplug work, enables MSI use, installs the register map, reads core frequency, initializes opregion/VBT, and disables hotplug interrupts initially. Output init creates scaling property, disables VGA, initializes CRT and LVDS, and conditionally initializes HDMI/DP outputs based on SDVO/DP detect bits. Save/restore captures display, PWM, panel, interrupt, and connector DPMS state around suspend. Hotplug IRQ handling schedules work that emits a DRM HPD event and clears port status. PM helpers write Cedarview APM registers and poll status.

## Dependencies
Depends on PCI config I/O, legacy I/O ports, DRM connector iteration and helper resume, Cedarview output files, GMA display save/restore, opregion/VBT parsing, register macros, and power definitions.

## Integration Points
The common psb driver selects `cdv_chip_ops` for Cedarview devices. `psb_modeset_init()` calls `ops->output_init()`, common backlight code uses `ops->backlight_*`, PM paths use `save_regs`, `restore_regs`, `power_down`, and `power_up`, and CRTC DPMS calls `update_wm`/`disable_sr`.

## Risks
Several low-level routines use root PCI config sideband access and fixed port offsets, which are hardware-sensitive. `cdv_power_down()` returns success even if polling never observes D3. The output detection path assumes SDVOB/C bits indicate HDMI rather than SDVO. Save/restore forcibly DPMSes all connectors, which can interact with userspace mode state during suspend transitions.

## Test/Build Signals
Runtime signals include Cedarview probe with VGA disabled, connector enumeration for CRT/LVDS/HDMI/DP, working hotplug events, PWM brightness control, suspend/resume register recovery, and watermark/self-refresh behavior with one versus two active pipes.
