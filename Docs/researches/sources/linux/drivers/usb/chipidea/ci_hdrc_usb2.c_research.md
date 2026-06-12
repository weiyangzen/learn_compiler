# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_usb2.c

## Purpose
`ci_hdrc_usb2.c` is the generic OF/platform USB2 ChipIdea glue driver. It supplies default or compatible-specific platform data, enables an optional clock, creates the generic `ci_hdrc` child, and handles simple runtime PM setup.

## Important APIs/Data Structures
`struct ci_hdrc_usb2_priv` stores the child platform device and optional clock. Static platform data variants cover generic ChipIdea USB2, Xilinx Zynq with PHY VBUS control, and LSI Zevio with shared registers and full-speed force flags. The driver callbacks are `ci_hdrc_usb2_probe` and `ci_hdrc_usb2_remove`.

## Control Flow
Probe uses existing platform data if provided or allocates a default copy. If OF match data is present, it overwrites platform data with the compatible-specific variant. It obtains and enables an optional clock, sets the platform data name, calls `ci_hdrc_add_device` with parent resources, stores private data, and enables no-callback runtime PM. Remove disables runtime PM, removes the child core, and disables the clock.

## Dependencies
It depends on platform device APIs, OF matching, optional clocks, runtime PM, PHY-related platform data flags, and the exported ChipIdea core creation/removal helpers.

## Integration Points
This file is the minimal bridge for device-tree systems using `chipidea,usb2`, `xlnx,zynq-usb-2.20a`, or `lsi,zevio-usb`. The generated child inherits the parent resources and selected platform data.

## Risks
Compatible-specific match data replaces any previously supplied platform data, so externally prepared fields can be lost if both are used. Clock enable failure aborts probe before child creation. The glue does not assign special PHY objects itself, relying on the core to discover them from the parent.

## Test/Build Signals
Build signals include generic ChipIdea glue selection. Runtime signals include optional clock enable success, child `ci_hdrc` registration, and correct platform flags reflected in core behavior for Zynq/Zevio boards.
