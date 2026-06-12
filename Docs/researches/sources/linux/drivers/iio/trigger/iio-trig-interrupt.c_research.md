# Research: sources/linux/drivers/iio/trigger/iio-trig-interrupt.c

## Purpose
This platform driver creates a generic IIO trigger backed by a platform IRQ resource.

## Important APIs/Data Structures
- `struct iio_interrupt_trigger_info` stores the IRQ number.
- `iio_interrupt_trigger_poll()` calls `iio_trigger_poll()` from the IRQ handler.
- `iio_interrupt_trigger_probe()` allocates the trigger and private data, requests the IRQ, and registers the trigger.
- `iio_interrupt_trigger_remove()` unregisters the trigger, frees the IRQ, and releases allocations.

## Control Flow
Probe fetches the first platform IRQ resource, derives IRQ trigger flags plus `IRQF_SHARED`, allocates `irqtrig%d`, attaches private state, requests the IRQ, registers the trigger, and stores it as platform data. Any IRQ invokes the poll handler and wakes IIO trigger consumers. Remove reverses registration and allocation order.

## Dependencies
The file depends on platform-device APIs, IRQ handling, slab allocation, and IIO trigger core. It is built by `CONFIG_IIO_INTERRUPT_TRIGGER`.

## Integration Points
Board/platform code can instantiate this driver with any IRQ resource to expose it as an IIO trigger. IIO buffered devices can then select the generated trigger by name.

## Risks
The IRQ is requested shared, so handler behavior must remain quick and robust against unrelated shared interrupts. There is no trigger validation callback, so device compatibility is left to consumers. Probe requires an IRQ resource; no firmware matching table is provided here.

## Test/Build Signals
Build with IIO trigger support. Runtime tests should instantiate a platform device with an IRQ, confirm `irqtrigN` appears, bind a buffered IIO device, generate interrupts, and remove the platform device cleanly.
