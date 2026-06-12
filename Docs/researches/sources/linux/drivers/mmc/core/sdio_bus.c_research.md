# Research: sources/linux/drivers/mmc/core/sdio_bus.c

## Purpose
`sdio_bus.c` implements the Linux driver-model bus for SDIO functions. It handles SDIO function device matching, sysfs attributes, uevents/modaliases, driver registration, probe/remove/shutdown, and allocation/lifetime of `struct sdio_func`.

## Important APIs/data structures
Public APIs include `sdio_register_bus()`, `sdio_unregister_bus()`, `__sdio_register_driver()`, `sdio_unregister_driver()`, `sdio_alloc_func()`, `sdio_add_func()`, and `sdio_remove_func()`. Central objects are `sdio_bus_type`, `sdio_dev_attrs`, `struct sdio_driver`, `struct sdio_device_id`, and `struct sdio_func`.

## Control flow
The bus `match` callback compares function class/vendor/device against a driver's ID table. Probe attaches a PM domain, increments `sdio_funcs_probed`, optionally resumes runtime PM, sets a default block size under host claim, and calls the function driver's probe. Remove powers the card if needed, calls the driver's remove, decrements probe count, cleans up leaked IRQ handlers, and unwinds runtime PM references. Allocation initializes a child `device`, temporary DMA-safe buffer, card reference, OF/ACPI association, and release callback.

## Dependencies
It depends on Linux driver core, PM runtime/domains, ACPI/OF helpers, sysfs, the MMC card/host structures, SDIO function APIs, and CIS tuple freeing from `sdio_cis.h`.

## Integration points
`sdio.c` creates functions with this file's allocation/add/remove helpers. SDIO client drivers register with this bus through `sdio_register_driver()` wrappers. Uevents expose `MODALIAS=sdio:c..v..d..` to module autoloading.

## Risks
Lifetime handling is delicate because function devices can reference common CIS tuples owned by the card. Runtime PM reference balancing must match probe/remove behavior. The source shows a duplicated `drv->name);` line in `sdio_bus_remove()` after a warning, which appears syntactically invalid and should be treated as a build-risk signal. Drivers that fail to release IRQ handlers are forcibly cleaned up with a warning.

## Test/build signals
Compile `sdio_bus.o`, register/unregister the SDIO bus, verify uevents/modaliases, bind and unbind an SDIO function driver, check runtime PM reference behavior, and test removal of a driver that claims an IRQ.
