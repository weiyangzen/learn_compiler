# Research: sources/linux/drivers/mfd/ucb1x00-core.c

## Purpose
This file implements the core MFD-style services for Philips UCB1x00 companion chips attached through the MCP bus. It centralizes register access locking, GPIO, ADC, IRQ demultiplexing, child-driver registration, and suspend/resume handling for UCB1x00 function drivers.

## Important APIs/Data Structures
- Exported GPIO/raw I/O helpers: `ucb1x00_io_set_dir()`, `ucb1x00_io_write()`, and `ucb1x00_io_read()`.
- Exported ADC helpers: `ucb1x00_adc_enable()`, `ucb1x00_adc_read()`, and `ucb1x00_adc_disable()`.
- Exported child-driver registry: `ucb1x00_register_driver()` and `ucb1x00_unregister_driver()`.
- Global lists `ucb1x00_drivers` and `ucb1x00_devices` are protected by `ucb1x00_mutex`.
- `ucb1x00_irqchip` implements nested IRQ mask, unmask, edge type, and wake callbacks for 16 UCB interrupt sources.
- `ucb1x00_class` owns lifetime release of allocated `struct ucb1x00` instances.

## Control Flow
Module init registers a device class and MCP driver. Probe deasserts platform reset if available, reads `UCB_ID`, validates the chip type, initializes the `struct ucb1x00` device, detects the physical IRQ by provoking an ADC interrupt, allocates 16 nested IRQ descriptors, installs a chained handler on the detected parent IRQ, optionally registers a 10-line gpiochip, stores MCP driver data, and invokes every already-registered UCB child driver.

The chained IRQ handler enables MCP communication, reads and clears `UCB_IE_STATUS`, dispatches each set bit with `generic_handle_irq(ucb->irq_base + i)`, and disables communication after draining the status word. Mask/unmask/type operations update cached rising/falling/mask bitmaps and write the UCB interrupt enable registers.

ADC users call `ucb1x00_adc_enable()` to take `adc_mutex`, enable the device and ADC, perform one or more `ucb1x00_adc_read()` conversions, then call `ucb1x00_adc_disable()` to power down ADC access and release the mutex. GPIO operations use `io_lock` around cached direction/output state and enable/disable MCP access as needed.

Suspend calls child suspend callbacks, then either programs wake-enabled interrupt masks and enables parent IRQ wake or asserts platform reset. Resume reverses reset/wake handling, restores GPIO output/direction registers, and calls child resume callbacks.

## Dependencies
- MCP bus APIs and platform data from the UCB1x00 header.
- Linux IRQ descriptor allocation/chained handler APIs, gpiolib, device class APIs, mutex/spinlock primitives, and PM helpers.
- UCB register definitions and MCP register read/write helpers.

## Integration Points
- Child modules such as the touchscreen and Assabet helper register `struct ucb1x00_driver` callbacks through this file.
- Platform data can provide reset handling, preferred IRQ base, GPIO base, and wake capability.
- The gpiochip exposes UCB GPIOs to gpiolib, with `to_irq()` mapping GPIO offsets onto nested UCB IRQ descriptors.
- The MCP driver alias `mcp:ucb1x00` binds the core to MCP-attached devices.

## Risks
- IRQ detection uses legacy `probe_irq_on()`/`probe_irq_off()` and busy-waits for ADC completion, which is fragile on unusual interrupt routing.
- `ucb1x00_add_dev()` does not roll back previously added child devices if a later child add fails during probe.
- The nested IRQs are allocated dynamically and freed on remove, so any child retaining IRQ numbers past remove would be unsafe.
- ADC reads spin/sleep until `UCB_ADC_DAT_VAL` appears and have no timeout.
- Register access depends on callers respecting the documented enable/disable requirements for raw I/O helpers.

## Test/Build Signals
- Build requires MCP bus support, gpiolib, IRQ, and PM infrastructure.
- Probe logs missing IDs, IRQ probe failure, IRQ allocation failure, and absence of `gpio_base`.
- Runtime validation should cover GPIO direction/output/input, nested interrupt delivery, ADC conversion serialization, child driver add/remove, and suspend/resume with and without wake-enabled UCB IRQs.
