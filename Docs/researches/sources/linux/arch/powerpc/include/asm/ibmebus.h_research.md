# Research: sources/linux/arch/powerpc/include/asm/ibmebus.h

## Purpose
Defines the IBM PowerPC eBus registration and IRQ request interface. It exposes a bus type plus driver hooks for platform devices attached through IBM eBus infrastructure.

## Important APIs/Data Structures
- `ibmebus_bus_type` is the exported Linux bus descriptor.
- `ibmebus_register_driver()` and `ibmebus_unregister_driver()` manage driver attachment.
- `ibmebus_request_irq()` and `ibmebus_free_irq()` provide bus-specific interrupt registration by IST value.

## Control Flow
- Platform drivers register against `ibmebus_bus_type`.
- Devices discovered via Open Firmware/platform-device infrastructure bind to those drivers.
- Drivers request bus interrupts through the eBus-specific wrapper rather than raw IRQ numbers.

## Dependencies
- Uses Linux device, interrupt, OF, and platform-bus infrastructure.

## Integration Points
- Sits between IBM firmware-described eBus devices and Linux platform drivers.
- The IRQ wrappers adapt bus-specific interrupt identifiers into generic handler registration.

## Risks
- Driver matching depends on OF/device-table correctness.
- Interrupt registration by IST rather than already-mapped IRQ can hide translation issues until runtime.

## Test/Build Signals
- Compile-time coverage follows IBM eBus support.
- Runtime validation requires driver bind/unbind and interrupt delivery on eBus-backed hardware.
