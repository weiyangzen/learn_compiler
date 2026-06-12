# Research: sources/linux/drivers/media/pci/mgb4/mgb4_trigger.h

## Purpose
`mgb4_trigger.h` declares MGB4 trigger device creation and teardown helpers.

## Important APIs/Data Structures
It declares `mgb4_trigger_create(struct mgb4_dev *)` returning `struct iio_dev *` and `mgb4_trigger_free(struct iio_dev *)`.

## Control Flow
Core calls create near the end of successful probe and free during removal before register/device state is released.

## Dependencies
It depends on `struct mgb4_dev` and Linux IIO device types.

## Integration Points
The header connects `mgb4_core.c` to the trigger implementation without exposing internal trigger attributes.

## Risks
Callers must tolerate a null/failed trigger device and must not free after core register state has disappeared.

## Test/Build Signals
Compile-time signal is linkage with `mgb4_trigger.c`; runtime signal is IIO trigger device presence when creation succeeds.
