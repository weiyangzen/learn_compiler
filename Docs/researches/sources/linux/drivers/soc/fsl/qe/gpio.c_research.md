# Research: sources/linux/drivers/soc/fsl/qe/gpio.c

## Purpose
This file implements a GPIO driver and legacy pin-multiplexing helper API for QE parallel I/O banks. It exposes GPIO operations through gpiolib and provides `qe_pin_*()` helpers for drivers that need to switch pins between firmware-configured dedicated functions and GPIO mode.

## Important APIs/Data Structures
`struct qe_gpio_chip` wraps `struct gpio_chip`, MMIO registers, a spinlock, a shadow `cpdata`, and saved PIO registers. `struct qe_pin` records a controller and local pin number. Exported APIs are `qe_pin_request()`, `qe_pin_free()`, `qe_pin_set_dedicated()`, and `qe_pin_set_gpio()`. GPIO callbacks include get, set, set-multiple, direction-input, and direction-output.

## Control Flow
`qe_gpio_probe()` allocates the chip, initializes callbacks, maps the PIO bank registers from the device tree, snapshots the firmware-provided register state, and registers the gpiochip. GPIO direction callbacks call `__par_io_config_pin()` to set QE PIO direction and assignment. `qe_pin_request()` obtains a GPIO descriptor non-exclusively, validates that it belongs to a QE pario bank, stores the local offset, and releases the descriptor.

## Dependencies
The file depends on gpiolib, GPIO descriptors, platform driver registration, big-endian MMIO accessors, and QE PIO register definitions from `<soc/fsl/qe/qe.h>`. It calls `__par_io_config_pin()` from `qe_io.c` and uses the compatible string `fsl,mpc8323-qe-pario-bank`.

## Integration Points
The Makefile builds this with `qe_ports_ic.o` under `CONFIG_QE_GPIO`. Other QE or board drivers can request pins through the exported legacy API while the same hardware is also exposed as normal Linux GPIOs.

## Risks
The custom pin API bypasses the generic pinctrl subsystem and relies on saved firmware state. `qe_pin_request()` computes local pin offset from global GPIO number and chip base, which can be fragile if gpiolib base behavior changes. Register updates use a lock and shadow for `cpdata`, but saved dedicated state may be stale if firmware or other code modifies registers after probe.

## Test/Build Signals
Probe success is indicated by successful `devm_gpiochip_add_data()`. Functional tests should verify GPIO input/output, set-multiple behavior, and switching a pin to GPIO and back to dedicated mode. Build requires `CONFIG_QE_GPIO` and the QE PIO definitions.
