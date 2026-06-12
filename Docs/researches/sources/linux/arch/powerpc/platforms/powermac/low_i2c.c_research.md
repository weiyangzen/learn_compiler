# Research: sources/linux/arch/powerpc/platforms/powermac/low_i2c.c

## Purpose
This file implements the PowerMac low-level I2C layer outside the generic Linux I2C core. It provides synchronous bus access across Keywest, PMU, and SMU controllers, exports a uniform bus API, and bridges selected I2C device-tree nodes into the platform-function framework.

## Important APIs and Data Structures
- `struct pmac_i2c_bus`: per-bus state with controller/bus nodes, flags, adapter, mode, open state, mutex, and `open/close/xfer` callbacks.
- `struct pmac_i2c_host_kw`: Keywest controller state, including MMIO base, IRQ, transfer buffers, completion, timer, and state machine fields.
- Exported bus APIs: `pmac_i2c_find_bus`, `pmac_i2c_get_dev_addr`, `pmac_i2c_open`, `pmac_i2c_close`, `pmac_i2c_setmode`, `pmac_i2c_xfer`, and adapter conversion helpers.
- PMF bridge handlers in `pmac_i2c_pfunc_handlers`, including `begin/end`, read/write, subaddressed I2C, RMW, mode selection, and compare operations.
- Init hooks: `pmac_i2c_init`, `pmac_pfunc_i2c_suspend`, `pmac_pfunc_i2c_resume`, and late platform-device creation.

## Control Flow
Initialization probes Keywest first, then PMU and SMU if configured, populates `pmac_i2c_busses`, and scans whitelisted child devices to register platform-function handlers. Runtime users open a bus with `pmac_i2c_open`, which locks the bus mutex, selects poll mode if required, and calls the host-specific `open` method. `pmac_i2c_xfer` then delegates to the bus `xfer` callback. The Keywest backend runs a state machine driven by ISR bits, timeouts, and optional polling. The PMF bridge allocates a temporary per-call instance in `pmac_i2c_do_begin`, performs one or more transfer opcodes, then closes and frees state in `pmac_i2c_do_end`.

## Dependencies
- Linux I2C, platform device, timer, completion, mutex, IRQ, slab, and OF support.
- Apple-specific PMU and SMU command paths.
- Platform-function support from `asm/pmac_pfunc.h`.
- Device-tree properties determine controller type, child device addressing, and the whitelist of nodes to instantiate through PMF.

## Integration Points
- Other PowerMac code uses the exported `pmac_i2c_*` APIs for direct bus access.
- PMF consumers issue abstract I2C opcodes that are executed through `pmac_i2c_pfunc_handlers`.
- Suspend/resume code calls `pmac_pfunc_i2c_suspend/resume` to replay `PMF_FLAGS_ON_SLEEP` and `PMF_FLAGS_ON_WAKE` functions on selected I2C devices.
- The file also creates late platform devices for buses after early probing is complete.

## Risks
- The implementation is explicitly synchronous and can be slow; comments note that Keywest currently uses sleeps instead of direct interrupt-driven completion for the higher-level integration.
- `pmac_i2c_force_poll` changes semantics during early boot and SMP init, so misuse can create ordering bugs or timeouts.
- PMF RMW semantics vary across firmware clients, and the file carries quirk flags to compensate.
- The whitelist-based PMF instantiation means unsupported I2C child devices are intentionally skipped.

## Test/Build Signals
- Build coverage depends on `CONFIG_ADB_PMU` and `CONFIG_PMAC_SMU` for PMU/SMU backends.
- `machine_arch_initcall(powermac, pmac_i2c_init)` and the later platform-device init are concrete integration points that should appear in boot flow.
- Runtime signals include successful bus discovery, interrupt or poll-driven transfers completing, and PMF-backed devices executing `on-init`, `on-sleep`, and `on-wake` functions without timeouts.
