# Research: sources/linux/include/linux/usb/chipidea.h

## Purpose
This header defines platform data, flags, cable state, and helper declarations for ChipIdea dual-role USB controllers.

## Important APIs/Data Structures
`struct ci_hdrc_cable` tracks extcon cable state and notifications. `struct ci_hdrc_platform_data` carries register offsets, power budget, PHY pointers, role mode, controller flags, event callback, VBUS regulator, OTG caps, burst settings, extcon state, pinctrl states, and platform hooks. APIs add/remove controller devices and query available role.

## Control Flow
Glue code fills platform data, adds a ChipIdea platform device, reacts to extcon events through cable state, and receives controller events through `notify_event`.

## Dependencies
It depends on extcon, USB OTG types, regulators, pinctrl, PHY abstractions, platform devices, and resources via including contexts.

## Integration Points
SoC glue drivers use this header to instantiate ChipIdea host/device/OTG controllers with board-specific quirks.

## Risks
Flag combinations drive hardware workarounds and role behavior. Incorrect PHY/VBUS/pinctrl hooks can break host/device switching or suspend.

## Test/Build Signals
Signals include ChipIdea glue builds, role-switch tests, extcon VBUS/ID events, runtime PM, and suspend/resume tests.
