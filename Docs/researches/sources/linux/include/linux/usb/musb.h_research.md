# Research: sources/linux/include/linux/usb/musb.h

## Purpose
Defines board/platform configuration for the Mentor Graphics USB (MUSB) dual-role controller.

## Important APIs/Data Structures
The header declares MUSB mode and multipoint constants plus `struct musb_hdrc_platform_data`, which carries mode, power, clock, FIFO configuration, DMA/board data, and controller-specific configuration. It also exposes MUSB configuration structures used by platform glue.

## Control Flow
Platform glue supplies `musb_hdrc_platform_data` when instantiating a MUSB controller. The MUSB core reads the mode, power budget, FIFO layout, and callbacks during probe, then registers the appropriate host, gadget, or OTG components.

## Dependencies
Depends on platform-device style registration and the MUSB core driver. It interacts with USB OTG mode values and board-specific PHY/power infrastructure.

## Integration Points
Integrates SoC-specific MUSB glue drivers with the generic MUSB controller core and, through that core, the USB HCD and gadget frameworks.

## Risks
Incorrect mode, FIFO sizing, or power data can break endpoint allocation and enumeration. Dual-role configurations require consistent platform and PHY behavior.

## Test/Build Signals
Signals include MUSB platform glue builds, host/gadget registration, FIFO allocation, DMA path operation, VBUS/ID role switching, and suspend/resume.
