# Research: sources/linux/drivers/media/cec/usb/Kconfig

## Purpose
This Kconfig file is the menu entry point for USB/serial-attached HDMI CEC adapters in the media CEC subsystem.

## Important APIs/Data Structures
It opens the menu `USB HDMI CEC adapters` and sources the subdirectory Kconfig files for Extron DA HD 4K Plus, Pulse Eight, and RainShadow adapters.

## Control Flow
There is no runtime flow. During configuration, enabling or browsing this menu exposes the driver-specific config symbols from the sourced files.

## Dependencies
It depends on Kconfig sourcing semantics and on the three listed subdirectories having their Kconfig files present.

## Integration Points
It integrates the USB/serio CEC drivers into the wider media CEC configuration hierarchy.

## Risks
If a sourced path is wrong or missing, menu configuration fails or a driver becomes unavailable for selection.

## Test/Build Signals
Configuration tools should display the USB HDMI CEC adapters menu and its sourced entries. Build signals follow from selecting individual child symbols.
