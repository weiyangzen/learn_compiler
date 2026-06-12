# Research: sources/linux/drivers/gpu/drm/vboxvideo/hgsmi_ch_setup.h

## Purpose
Defines HGSMI setup channel protocol values and structures used to publish host flags in guest VRAM.

## Important APIs/Data Structures
- `HGSMI_CC_HOST_FLAGS_LOCATION` identifies the setup command.
- `struct hgsmi_buffer_location` carries host flag offset and length.
- `struct hgsmi_host_flags` and `HGSMIHOSTFLAGS_*` bits describe pending command, IRQ, vsync, hotplug, and cursor capability events.

## Control Flow
- The guest reports the location of a `hgsmi_host_flags` region; the host later writes event bits there and the IRQ path reads them.

## Dependencies
- Depends on packed protocol layout and shared use with `hgsmi_base.c`, `vbox_irq.c`, and `vbox_drv.h` offset macros.

## Integration Points
- Provides constants for `hgsmi_report_flags_location()` and IRQ flag interpretation.

## Risks
- Packed layout and bit values must match the VirtualBox host protocol exactly.

## Test/Build Signals
- Runtime signal is valid hotplug/IRQ handling through host flag bits.
