# Research: sources/linux/drivers/i2c/busses/i2c-rk3x.c

## Purpose
This file implements the Rockchip RK3xxx family I2C adapter. It supports several SoC variants, two timing calculation algorithms, clock-rate notifications, interrupt-driven transfers, and an atomic polling transfer mode.

## Important APIs/Data Structures
`struct rk3x_i2c` contains adapter state, device pointer, SoC data, MMIO registers, clocks, clock notifier, IRQ, parsed timings, lock/wait queue, active message metadata, and state-machine fields. `enum rk3x_i2c_state` models idle/start/read/write/stop. `struct rk3x_i2c_soc_data` selects GRF offset and timing callback. `struct rk3x_i2c_calced_timings` stores low/high dividers and tuning bits. `rk3x_i2c_algorithm` exposes `.xfer`, `.xfer_atomic`, and protocol-mangling functionality.

## Control Flow
Probe parses firmware timings, maps registers, optionally switches controller mode through a Rockchip GRF regmap, requests the IRQ, acquires bus/peripheral clocks, registers a clock notifier, calculates dividers, and adds the adapter. `rk3x_i2c_xfer_common()` enables clocks, sets up one or two messages at a time, starts the controller, then waits via interrupt wait queue or polling. IRQ handling reads pending bits, maps NACK to `-ENXIO` unless ignored, and dispatches by state. Start handling chooses transmit or receive mode; write handling fills the hardware TX buffer; read handling drains up to 32 bytes per chunk; stop handling clears STOP and wakes waiters.

## Dependencies
The driver uses the Linux I2C core, platform/OF APIs, MMIO accessors, interrupts, wait queues, spinlocks, clock framework including notifiers, syscon/regmap for GRF setup, and standard I2C timing parsing.

## Integration Points
OF compatibles bind RV1108, RV1126, RK3066, RK3188, RK3228, RK3288, and RK3399 to timing implementations and GRF offsets. `i2c_add_adapter()` registers the adapter. The clock notifier validates rate changes and updates dividers before or after clock scaling depending on direction.

## Risks
The hardware lacks true repeated START, so the driver resets internal state and issues a normal START between messages. Combined small write/read transfers use register-address hardware paths and depend on message shape. Timing math includes many spec constraints and can silently clamp overly fast requests or return best-effort values for slow requests. Atomic polling disables IRQs and reuses the IRQ routine, so lock and wakeup assumptions are important.

## Test/Build Signals
Build registration is `module_platform_driver(rk3x_i2c_driver)` with an OF device table. Runtime diagnostics include warnings for unexpected IRQ states, timing reachability warnings, GRF errors, and clock acquisition failures. Tests should cover single write/read, combined register read, long reads over 32 bytes, NACK with and without `I2C_M_IGNORE_NAK`, timeout STOP forcing, clock-rate notifier paths, v0/v1 timing variants, and atomic transfers.
