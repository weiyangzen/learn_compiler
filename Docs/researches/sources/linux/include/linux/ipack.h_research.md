# Research: sources/linux/include/linux/ipack.h

## Purpose
This header defines the kernel IndustryPack bus interface. It models carrier boards, mezzanine devices, ID PROM metadata, device-driver match tables, and bus operations used by carrier and module drivers.

## Important APIs and Data Structures
Key definitions include ID PROM offsets, IPack ID format/vendor/device constants, `enum ipack_space`, `struct ipack_region`, `struct ipack_device`, `struct ipack_driver_ops`, `struct ipack_driver`, `struct ipack_bus_ops`, and `struct ipack_bus_device`. Public APIs cover bus registration, driver registration, device initialization/add/delete, and reference handling. Match helpers are `DEFINE_IPACK_DEVICE_TABLE()` and `IPACK_DEVICE()`.

## Control Flow
A carrier driver registers a bus with slot count and `ipack_bus_ops`, initializes each detected `ipack_device`, then adds it to the driver core. IPack device drivers register an ID table and probe/remove callbacks. Mezzanine drivers call carrier ops for IRQs, clock rate, timeout, and error state.

## Dependencies
The header depends on Linux device-model, module, interrupt, and mod-devicetable definitions. Carrier lifetime is guarded with `try_module_get()` and `module_put()`.

## Integration Points
It integrates with the generic driver core through `struct device` and `struct device_driver`, and with board-specific carrier drivers through `ipack_bus_ops`.

## Risks
The comments warn that mapped memory endianness differs across carrier types, so direct access can be wrong unless carrier ops mediate it. Device lifetime is reference-count sensitive after `ipack_device_init()`.

## Test/Build Signals
Builds should cover carrier and mezzanine drivers using IPack tables. Runtime signals include successful bus registration, probe matching, IRQ request/free paths, clock setting validation, and correct cleanup via `ipack_put_device()`.
