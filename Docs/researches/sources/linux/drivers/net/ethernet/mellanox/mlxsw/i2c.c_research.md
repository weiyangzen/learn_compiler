# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/i2c.c

## Purpose
`i2c.c` implements the `mlxsw` I2C bus transport. It probes an I2C-attached switch ASIC, discovers local mailbox offsets, executes register and firmware commands over I2C, optionally wires IRQ work, and registers the device with the common `mlxsw_core` bus layer.

## Important APIs/Data Structures
- `struct mlxsw_i2c` stores command mailbox offsets/sizes, command lock, device/core pointers, bus info, block size, platform data, optional IRQ work, and IRQ number.
- `mlxsw_i2c_bus` implements `struct mlxsw_bus` callbacks: `.init`, `.fini`, `.cmd_exec`, and no-op SKB transmit hooks.
- `mlxsw_i2c_driver_register()` and `mlxsw_i2c_driver_unregister()` inject common probe/remove callbacks into a caller-provided `struct i2c_driver`.
- Internal helpers manage mailbox discovery, command posting, GO-bit polling, chunked mailbox reads/writes, and IRQ setup.

## Control Flow
Probe allocates private state, validates adapter transfer limits, selects block size, initializes the command mutex, posts an immediate `QUERY_FW` transaction, waits for GO-bit completion, reads mailbox offsets from CIR2 space, fills `bus_info`, initializes optional IRQ support, and registers with `mlxsw_core_bus_device_register()`. Command execution serializes on `cmd.lock`, writes input mailboxes in chunks, posts either register-access or init commands, waits for completion status, then reads output mailbox chunks. Core init queries firmware revision and resources through normal command helpers. Remove unregisters the core bus device, tears down IRQ handling, and destroys the lock.

## Dependencies
The file depends on Linux I2C, platform data from `mlxreg`, IRQ/workqueue primitives, jiffies timeouts, `cmd.h`, `core.h`, `resources.h`, and the public declaration in `i2c.h`. It optionally depends on `CONFIG_MLXREG_HOTPLUG` for IRQ availability.

## Integration Points
This transport is used by `minimal.c` through `mlxsw_i2c_driver_register()`. It provides command execution to the core but does not carry packet TX/RX; `skb_transmit_busy()` always returns false and `skb_transmit()` returns success without sending. IRQs schedule `mlxsw_core_irq_event_handlers_call()` so shared core event handlers can run when the platform supports the interrupt path.

## Risks
I2C command execution is timeout and retry sensitive; bad adapter limits, partial transfers, or stuck GO bits return errors and can prevent device registration. The read/write loops use block-size chunking based on adapter quirks, so incorrect quirk data can cause unsupported transfers. The no-op packet transmit methods mean this bus is suitable for management/minimal use, not full packet I/O. IRQ handler returns `IRQ_NONE` because it shares a line, which depends on the platform's main handler behavior.

## Test/Build Signals
Build requires `CONFIG_MLXSW_I2C` and I2C APIs. Runtime signals include probe logs showing input/output mailbox sizes and offsets, successful `mlxsw_core_bus_device_register()`, firmware/resource query success, and command paths completing without GO-bit timeout or bad completion status.
