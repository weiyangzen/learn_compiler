# Research: sources/linux/drivers/iio/dummy/iio_dummy_evgen.c

## Purpose
This file implements a companion fake event generator for the IIO simple dummy driver. It creates a simulated IRQ domain and sysfs `poke_ev*` attributes so userspace can trigger dummy IIO events without hardware.

## Important APIs and Data Structures
`struct iio_dummy_eventgen` contains ten fake register slots, an in-use bitmap, a mutex, and an IRQ simulator domain. A single global `iio_evgen` instance owns the fake device. Exported APIs are `iio_dummy_evgen_get_irq()`, `iio_dummy_evgen_release_irq()`, and `iio_dummy_evgen_get_regs()`.

## Control Flow
Module init allocates the singleton, creates an IRQ simulation domain with ten slots, initializes a device on `iio_bus_type`, and adds sysfs attributes `poke_ev0` through `poke_ev9`. Clients request a free IRQ mapping, get the associated fake registers, and release the mapping on cleanup. Writing an event value to a poke attribute records `reg_id` and `reg_data`, finds the mapped IRQ, and sets the IRQ chip pending state.

## Dependencies
The file depends on IRQ simulation (`irq_domain_create_sim()` and `irq_set_irqchip_state()`), the IIO bus type, sysfs/IIO device attributes, module export APIs, and mutex protection.

## Integration Points
`iio_simple_dummy_events.c` consumes the exported IRQ and register helpers. The Kconfig symbol `IIO_DUMMY_EVGEN` selects `IRQ_SIM`, and the Makefile builds this as `iio_dummy_evgen.o`.

## Risks
The implementation intentionally supports only one singleton event generator. `iio_dummy_evgen_release_irq()` assumes a valid IRQ and global instance. `iio_evgen_poke()` does not verify that a mapping exists before setting pending state, so poking an unused slot depends on IRQ core behavior.

## Test/Build Signals
Build requires IRQ simulation and IIO bus APIs. Runtime checks include module load creating `/sys/bus/iio/devices/iio_evgen`, allocation of up to ten IRQs, writes to poke attributes delivering threaded dummy events, and release paths clearing `inuse`.
