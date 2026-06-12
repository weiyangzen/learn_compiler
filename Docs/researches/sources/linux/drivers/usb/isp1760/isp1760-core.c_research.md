# Research: sources/linux/drivers/usb/isp1760/isp1760-core.c

## Purpose
Provides common registration, reset, register-map setup, chip-variant abstraction, memory layout selection, and host/gadget coordination for ISP1760/ISP1761/ISP1763 controllers.

## Important APIs/Data Structures
Exports `isp1760_register()`, `isp1760_unregister()`, and `isp1760_set_pullup()`. Defines ISP1760/1761 and ISP1763 memory layouts, host/device regmap configurations, volatile register ranges, and `reg_field` arrays for host and device controller fields. `struct isp1760_device` from `isp1760-core.h` owns the shared HCD and UDC substructures.

## Control Flow
`isp1760_register()` validates that at least one enabled role can register, allocates the shared device, maps MMIO, builds host and device regmaps, allocates all regmap fields, picks the chip memory layout, resets and configures the core, then registers the HCD and UDC as configured. `isp1760_init_core()` toggles optional reset GPIO, resets the chip, applies bus-width/interrupt/overcurrent/DMA polarity flags, configures shared IRQ behavior for ISP1761, and sets OTG-control bits for host or peripheral wiring. Unregister tears down UDC then HCD.

## Dependencies
Depends on device-managed allocation, GPIO descriptors, MMIO mapping, regmap MMIO, regmap fields, USB subsystem availability, and local HCD/UDC headers. Board details enter through `devflags` supplied by `isp1760-if.c`.

## Integration Points
Called by platform and PCI glue in `isp1760-if.c`. It initializes the shared register access used by `isp1760-hcd.c` and `isp1760-udc.c`. `isp1760_set_pullup()` is called by the UDC gadget operations to control the data-line pullup through shared OTG-control fields.

## Risks
Variant-specific register field arrays must match enum indexes in `isp1760-regs.h`; wrong mapping silently programs wrong hardware bits. ISP1760/1761 reject 8-bit data bus mode, while ISP1763 rejects analog overcurrent. The UDC regmap is initialized even if gadget support is not later registered, so bad device-controller field definitions can still break common registration.

## Test/Build Signals
Build signals include matching `HC_FIELD_MAX` and `DC_FIELD_MAX` arrays and successful linkage with optional HCD/UDC stubs or implementations. Runtime signals include scratch tests in the role drivers, the core bus-width/overcurrent info log, GPIO reset behavior, and clean fallback if neither HCD nor UDC is enabled.
