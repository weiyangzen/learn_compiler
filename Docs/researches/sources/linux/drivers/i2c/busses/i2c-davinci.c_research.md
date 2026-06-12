# Research: sources/linux/drivers/i2c/busses/i2c-davinci.c

## Purpose
This file implements the TI DaVinci/Keystone I2C controller driver. It provides master-mode I2C and SMBus emulation with interrupt-driven byte transfer, runtime PM, optional bus recovery using controller GPIO-style pins, and CPU frequency transition handling when enabled.

## Important APIs/Data Structures
`struct davinci_i2c_dev` contains MMIO base, completion, clock, IRQ, current buffer state, command error flags, adapter, optional cpufreq notifier, bus frequency, and `has_pfunc` recovery capability. Register and bit macros describe OAR, STR, MDR, IMR, data, clock, and pin-function registers. `i2c_davinci_algo` supplies `.xfer = i2c_davinci_xfer` and functionality including protocol mangling.

## Control Flow
`davinci_i2c_probe()` obtains IRQ, bus frequency, clock, registers, enables runtime PM, initializes hardware with `i2c_davinci_init()`, requests IRQ, registers cpufreq notifier, configures adapter metadata, optional recovery info, and calls `i2c_add_numbered_adapter()`. `i2c_davinci_xfer()` resumes the device, waits for a non-busy bus, and processes each message through `i2c_davinci_xfer_msg()`. That routine programs target address, count, mode flags, primes the first TX byte to avoid races, starts the transfer, waits for completion, and converts command errors into Linux errno. `i2c_davinci_isr()` handles arbitration loss, NACK, ARDY, RDR, XRDY, SCD, and address-as-slave cases.

## Dependencies
The driver depends on platform device resources, clocks, runtime PM, generic I2C recovery infrastructure, optional GPIO-like controller pin function registers, and optional CPU frequency notifiers. It matches `ti,davinci-i2c`, `ti,keystone-i2c`, and platform ID `i2c_davinci`.

## Integration Points
It registers during `subsys_initcall()` because I2C may be needed early. Device properties include `clock-frequency` and `ti,has-pfunc`. Runtime PM autosuspend is used around transfers. If `ti,has-pfunc` is present, `i2c_generic_scl_recovery` is wired through controller register callbacks.

## Risks
The controller has subtle interrupt races: the driver writes MDR before STT and primes DXR before start to avoid early XRDY/NACK ordering problems. Timeout recovery depends on `i2c_recover_bus()` and may still fail on hardware shorts. `DAVINCI_I2C_OWN_ADDRESS` is reserved and transfers to it are rejected. Cpufreq transitions reset/recompute dividers under the I2C bus lock.

## Test/Build Signals
Build signals include I2C, platform, runtime PM, and optional CPU_FREQ. Runtime verification should cover standard and fast mode timing, IRQ-driven read/write, repeated messages, NACK/arbitration loss handling, recovery on busy bus, suspend/resume, and cpufreq transitions when configured.
