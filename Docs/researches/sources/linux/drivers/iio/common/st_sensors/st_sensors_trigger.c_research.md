# Research: sources/linux/drivers/iio/common/st_sensors/st_sensors_trigger.c

## Purpose
Implements common IIO trigger allocation and IRQ handling for ST sensors with data-ready interrupt support.

## Important APIs/Data Structures
- `st_sensors_allocate_trigger()` creates, configures, requests IRQ for, registers, and attaches an IIO trigger.
- `st_sensors_validate_device()` ensures a trigger is used only with its owning IIO device.
- Internal IRQ handlers timestamp top-half entry, check data-ready status, poll the trigger, and loop for edge-triggered missed samples.
- `struct st_sensor_data` fields used include IRQ number, trigger pointer, data-ready settings, open-drain state, hardware timestamp, and edge/level flags.

## Control Flow
Trigger allocation creates an IIO trigger named from the device, sets driver data and ops, interprets IRQ trigger type, optionally configures active-low hardware, rejects edge IRQs without a status register, adds oneshot/shared flags as needed, requests a threaded IRQ, registers the trigger, and attaches it to the IIO device. The IRQ top half records a timestamp and wakes the thread. The thread checks whether this sensor has data ready, polls the trigger, and for edge IRQs loops while new samples remain pending.

## Dependencies
Depends on IRQ trigger type APIs, IIO trigger APIs, regmap status reads, and `st_sensors_write_data_with_mask()` from the local ST core header.

## Integration Points
Concrete ST sensor drivers call `st_sensors_allocate_trigger()` after bus/core initialization. The trigger handler pairs with `st_sensors_trigger_handler()` from the buffer helper for sample reads.

## Risks
Open-drain shared IRQ handling requires a readable status register; otherwise shared interrupt attribution is unsafe. Edge IRQs without a data-ready status register are rejected. Hardware active-low setup depends on sensor settings containing the right address/mask.

## Test/Build Signals
Build requires `CONFIG_IIO_TRIGGER` for inclusion in the composite ST module. Runtime signals include trigger registration, successful IRQ request, accurate timestamps, no spurious IRQ storms, and correct behavior for rising/falling/high/low IRQ configurations.
