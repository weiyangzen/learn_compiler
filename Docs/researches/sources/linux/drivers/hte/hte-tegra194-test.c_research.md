# Research: sources/linux/drivers/hte/hte-tegra194-test.c

## Purpose
This file is a sample NVIDIA Tegra HTE consumer/test driver. It demonstrates requesting timestamps for a GPIO line and LIC IRQ line, toggling an output GPIO to generate GPIO events, and logging timestamp callbacks.

## Important APIs/Data Structures
- Global `struct tegra_hte_test hte` stores input/output GPIO descriptors, input IRQ, device pointer, timestamp descriptor array, timer, and an unused kobject pointer.
- `process_hw_ts()` is the HTE callback that logs line ID, sequence, timestamp, and edge inferred from `raw_level`.
- `gpio_timer_cb()` toggles the output GPIO every eight seconds after an initial five-second start.
- `tegra_hte_test_probe()` acquires GPIOs, requests a GPIO IRQ, counts timestamp entries, initializes descriptors, obtains HTE descriptors, and requests timestamp callbacks.

## Control Flow
- Probe stores the device, gets `out` and `in` GPIOs, configures directions, maps the input GPIO to an IRQ, and requests a rising-edge IRQ with a minimal handler.
- It calls `of_hte_req_count()` to determine how many `timestamps` entries the device tree requested.
- For each timestamp entry, it initializes line attributes. The first descriptor passes the input GPIO as line data for GPIO timestamping; later descriptors pass no line data for LIC-style lines.
- Each descriptor is resolved with `hte_ts_get()` and requested with `devm_hte_request_ts_ns()`, using `process_hw_ts()` as the primary callback.
- A timer toggles the output GPIO periodically to stimulate the input GPIO when the pins are externally shorted.
- Remove frees the IRQ/GPIOs and deletes the timer.

## Dependencies
- Depends on HTE consumer APIs from `linux/hte.h`, GPIO consumer APIs, IRQ APIs, OF platform matching, timers, and module platform-driver helpers.
- Requires a DT node compatible with `nvidia,tegra194-hte-test` and properties matching the source comment: `in-gpio`, `out-gpio`, `timestamps`, and `timestamp-names`.
- Requires external wiring between output and input GPIOs for the GPIO part of the test.

## Integration Points
- Consumes the Tegra HTE provider through device-tree `timestamps` phandles.
- Uses a normal GPIO IRQ request to define edge behavior and provide line activity for HTE.
- Logs callback output through `pr_info()` rather than exposing a userspace ABI.

## Risks
- The driver uses one global `hte` instance, so it is not safe for multiple device instances.
- Error handling after `devm_hte_request_ts_ns()` failure jumps to `free_irq` and relies on managed cleanup for requested descriptors; mixed manual/devm cleanup needs careful ordering.
- `process_hw_ts()` leaves `edge` uninitialized unless `raw_level < 0`, but the printed expression only uses `edge` when `raw_level < 0`; this is subtle and fragile.
- Remove frees GPIOs/IRQ before deleting the timer, so an in-flight timer could touch a released output GPIO if removal races.

## Test/Build Signals
- Built with `CONFIG_HTE_TEGRA194_TEST`.
- Probe logs total requested lines and callback logs `HW timestamp(<line>: <seq>): <timestamp>, edge: <edge>`.
- Functional testing requires the Tegra provider, matching DT, and the documented GPIO loopback or LIC interrupt activity.
