# Research: sources/linux/arch/powerpc/platforms/83xx/mcu_mpc8349emitx.c

## Purpose
This driver supports the external MCU found on MPC8349E-mITX-compatible systems. It exposes two MCU-controlled GPIOs, a power-off path, and a polling thread that converts a button-status bit into `ctrl_alt_del()`.

## Important APIs/Data Structures
`struct mcu` stores the I2C client, GPIO chip, cached control register, and mutex. `glob_mcu` and `shutdown_thread` maintain singleton-style global integration for power-off and button polling. The file registers an `i2c_driver`.

## Control Flow
Probe allocates state, reads the MCU control register, adds the GPIO chip, optionally claims `pm_power_off`, creates a `status` sysfs file, and launches `shutdown_thread_fn()`. The thread polls `MCU_REG_CTRL` once per second, clears the button bit when seen, and invokes `ctrl_alt_del()`. Power-off writes the cached control byte with `MCU_CTRL_POFF` set. Remove stops the thread, tears down sysfs and GPIOs, and releases the global power-off hook if owned.

## Dependencies
Depends on the I2C SMBus API, gpiolib, kthreads, sysfs device attributes, and the global `pm_power_off` machine hook.

## Integration Points
Integrates with system shutdown through `pm_power_off`, with userspace via `/sys/.../status`, and with the GPIO subsystem via a two-line chip.

## Risks
The design is effectively singleton/global and notes a race around `pm_power_off`. Button handling is polling-based rather than interrupt-driven, and control-register bit meanings were inferred empirically rather than from formal hardware documentation.

## Test/Build Signals
Build signals are successful `module_i2c_driver()` registration and gpiolib linkage. Runtime signals include the power-off-service info log, sysfs status reads, and button-triggered `ctrl_alt_del()` events.
