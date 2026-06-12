# Research: sources/linux/drivers/iio/dummy/iio_dummy_evgen.h

## Purpose
This header declares the small contract between the fake IIO event generator and its dummy-driver clients. It defines the fake register payload and helper functions for allocating, releasing, and locating simulated IRQ state.

## Important APIs and Data Structures
`struct iio_dummy_regs` contains `reg_id` and `reg_data`, which are filled by the event-generator sysfs poke path and read by the dummy event handler. The exported functions are `iio_dummy_evgen_get_regs(int irq)`, `iio_dummy_evgen_get_irq(void)`, and `iio_dummy_evgen_release_irq(int irq)`.

## Control Flow
Client code requests an IRQ, stores the returned register pointer, handles events using that register data, and releases the IRQ during unregister. The header itself has no executable flow.

## Dependencies
The type uses `u32`, so it relies on kernel integer typedefs available through included kernel headers in consumers. Its implementation lives in `iio_dummy_evgen.c`.

## Integration Points
`iio_simple_dummy_events.c` includes this header to wire fake event interrupts into the IIO event API. Kconfig ensures the implementation is selected when dummy event support is enabled.

## Risks
There is no stubbed fallback in this header, so callers must only compile when the event generator implementation is available. The register structure is intentionally minimal and tied to the dummy event handler's interpretation of `reg_data`.

## Test/Build Signals
Successful event-enabled dummy builds validate the declarations. Runtime validation is indirect: acquiring an IRQ and receiving fake register values in the event handler confirms the header contract.
