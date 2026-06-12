# Research: sources/linux/include/linux/usb/rzv2m_usb3drd.h

## Purpose
Declares the Renesas RZ/V2M USB3 dual-role-device reset interface.

## Important APIs/Data Structures
`struct rzv2m_usb3drd` represents the controller glue object. `rzv2m_usb3drd_reset(struct device *dev, bool host)` resets the dual-role block for host or device mode, with an inline no-op stub when support is disabled.

## Control Flow
Host or gadget glue calls the reset helper during probe or role transition, passing whether the target mode is host. The implementation performs SoC-specific reset sequencing.

## Dependencies
Depends on RZ/V2M USB3 DRD driver configuration and device infrastructure.

## Integration Points
Integrates SoC-specific reset control with generic xHCI/gadget or role-switch flows for the RZ/V2M USB3 block.

## Risks
Reset timing and mode selection are hardware-sensitive. The no-op stub means callers must not assume a reset occurred when the driver is not enabled.

## Test/Build Signals
Signals include builds with and without RZ/V2M support, role-specific reset during probe, host/device mode enumeration, and role-switch reset sequencing.
