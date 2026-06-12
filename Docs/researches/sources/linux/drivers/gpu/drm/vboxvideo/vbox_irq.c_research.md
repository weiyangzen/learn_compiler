# Research: sources/linux/drivers/gpu/drm/vboxvideo/vbox_irq.c

## Purpose
Handles VirtualBox graphics IRQs, hotplug work, and mode-hint refresh from host flags.

## Important APIs/Data Structures
- `vbox_irq_init()` initializes hotplug work, reads initial mode hints, and registers a shared PCI IRQ.
- `vbox_irq_fini()` frees the IRQ and flushes hotplug work.
- `vbox_report_hotplug()` schedules the hotplug worker.

## Control Flow
- IRQ handler reads host flags from guest heap, ignores unrelated shared IRQs, schedules hotplug work for hotplug/cursor capability events, clears host IRQ state, and returns handled.
- Hotplug worker queries mode hints, updates connector/crtc hint fields under the connection mutex, informs host about disconnected screens, and emits a DRM hotplug event.

## Dependencies
- Depends on PCI IRQ registration, DRM probe helper hotplug events, HGSMI host flags, mode hint commands, and connector iteration.

## Integration Points
- Consumes guest heap host flags reported by `hgsmi_report_flags_location()` and updates KMS objects created by `vbox_mode.c`.

## Risks
- VirtualBox host quirks require interpreting hotplug bits only when VSYNC is absent.
- Mode hints are sanitized to avoid overlapping layouts; incorrect sanitization affects desktop layout and pointer mapping.

## Test/Build Signals
- Runtime signals include IRQ handling, connector hotplug events, refreshed mode hints, and updated suggested offsets.
