# Research: sources/linux/drivers/media/cec/platform/cec-gpio/cec-gpio.c

## Purpose
This file implements a generic GPIO-backed CEC adapter using the CEC software-pin engine. It drives the CEC line as open-drain GPIO and optionally reports HPD and 5V GPIO state changes to userspace.

## Important APIs/Data Structures
`struct cec_gpio` stores the CEC adapter, notifier, device, CEC/HPD/5V GPIO descriptors, IRQ numbers, cached signal state, and timestamps. `cec_gpio_pin_ops` provides `read`, `low`, `high`, `enable_irq`, `disable_irq`, `status`, `read_hpd`, and `read_5v` callbacks to `cec_pin_allocate_adapter()`.

## Control Flow
Probe parses an `hdmi-phandle` for notifier pairing or falls back to direct physical-address control, acquires the CEC GPIO as open-drain output-high, optionally acquires HPD and 5V inputs, allocates a pin adapter, requests CEC edge IRQ with `IRQF_NO_AUTOEN`, requests threaded HPD/5V IRQs, registers a notifier if an HDMI device was found, and registers the adapter. CEC IRQs call `cec_pin_changed()`; HPD/5V threaded handlers sample GPIOs and queue pin events. Remove unregisters notifier and adapter.

## Dependencies
The driver depends on platform devices, gpiod consumer APIs, interrupts, the CEC notifier, and the CEC pin engine. Kconfig requires `PREEMPTION` or `COMPILE_TEST`, selects `GPIOLIB`, `CEC_CORE`, `CEC_PIN`, and `CEC_NOTIFIER`.

## Integration Points
This is the primary in-tree user of the software-pin CEC engine in the listed files. It connects device-tree GPIO resources and optional HDMI phandle data to the generic CEC adapter API.

## Risks
Bit-banged CEC timing depends on GPIO latency and scheduler behavior. IRQ enable/disable is controlled by the pin engine and uses a disabled-by-default CEC IRQ. The local source contains a duplicated `unreg_notifier:` label, which is a compile-time risk in this snapshot. If no HDMI phandle exists, userspace or the adapter must provide physical address because `CEC_CAP_PHYS_ADDR` is added.

## Test/Build Signals
Signals include successful `CEC_GPIO` builds, device-tree probe with required `cec-gpios` and optional `hpd-gpios`/`v5-gpios`, `/dev/cec*` registration, monitor-pin events from CEC edges, HPD/5V event delivery, and clean remove without stale notifier state.
