# Research: sources/linux/include/linux/usb/ulpi.h

## Purpose
Provides ULPI OTG PHY integration definitions, including flag bits for OTG, interface-control, and function-control register behavior plus a helper for creating an OTG ULPI PHY instance.

## Important APIs/Data Structures
Exports ULPI flag macros such as `ULPI_OTG_DRVVBUS`, interface control flags, function-control flags, `devm_otg_ulpi_create`, and `ulpi_viewport_access_ops`. The helper is conditionally available when the ULPI viewport support is built.

## Control Flow
A USB controller driver supplies viewport access operations, creates a managed ULPI PHY, and then uses the flag definitions to describe register behavior and OTG capabilities. If the feature is disabled, the inline helper returns an error pointer.

## Dependencies
Includes `linux/usb/otg.h` and `linux/ulpi/regs.h`. It depends on USB PHY core abstractions and ULPI register definitions outside this header.

## Integration Points
Used by USB host/device controller drivers with ULPI-connected PHYs, especially OTG-capable SoCs exposing viewport access rather than direct ULPI bus access.

## Risks
Incorrect flag combinations can drive VBUS, pullups, or line states incorrectly. Disabled configuration stubs must be handled by callers. Hardware-specific viewport access needs strict serialization in the implementing driver.

## Test/Build Signals
Build signals are controller drivers that call `devm_otg_ulpi_create`. Runtime validation includes PHY creation, register access through viewport ops, OTG ID/VBUS behavior, suspend/resume, and error handling when ULPI support is absent.
