# Research: sources/linux/include/linux/timb_gpio.h

## Purpose
Defines platform data for the Timberdale FPGA GPIO driver.

## Important APIs/Data Structures
`struct timbgpio_platform_data` carries `gpio_base`, `nr_pins`, and `irq_base`. Negative base values request dynamic GPIO numbering or indicate no IRQ support.

## Control Flow
Platform setup passes this data to the GPIO driver during probe. The driver registers the requested number of pins and optionally maps one IRQ per pin starting at `irq_base`.

## Dependencies
The header is self-contained apart from normal kernel integer definitions.

## Integration Points
Timberdale MFD/board code and the GPIO subsystem driver use this structure to agree on GPIO and IRQ numbering.

## Risks
`nr_pins` must match hardware capability and documented 1-32 range. Static GPIO or IRQ bases can conflict with other platform resources.

## Test/Build Signals
Build Timberdale GPIO support. Runtime tests should verify dynamic/static GPIO numbering, IRQ-less operation, IRQ-per-pin registration, and boundary pin counts.
