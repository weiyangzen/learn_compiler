# Research: sources/linux/drivers/watchdog/pika_wdt.c

## Purpose
This file implements a legacy miscdevice watchdog for PIKA FPGA-based systems. It uses a kernel timer to keep a short hardware watchdog alive while userspace maintains a longer heartbeat deadline.

## Important APIs/data structures
Global `pikawdt_private` stores FPGA MMIO base, next heartbeat jiffies, open bit, magic-close flag, bootstatus, and ping timer. `ident` advertises watchdog capabilities and firmware version. `pikawdt_fops` implements miscdevice open, release, write, and ioctl.

## Control flow
Module init finds and maps the `pika,fpga` node, reads firmware version, maps `pika,fpga-sd` to read watchdog POST status, initializes the timer, and registers `/dev/watchdog`. `pikawdt_reset()` writes the FPGA reset-control register, enabling the hardware watchdog with a short timeout. The timer callback keeps resetting hardware while userspace heartbeat remains fresh or while no file is open and nowayout is false; otherwise it stops pinging and logs a critical reset warning. Open enforces single-open and starts the timer. Write scans for magic close and updates the heartbeat deadline. Release deletes the internal timer when close is unexpected according to current flag logic, clears open state, and resets magic-close state.

## Dependencies
The driver depends on OF node lookup/mapping, big-endian MMIO accessors, timers, miscdevice support, watchdog ioctls, and userspace copy helpers.

## Integration points
It does not bind through platform driver infrastructure; it uses `module_init()` and OF compatible node searches. Userspace integration is through the global `/dev/watchdog` misc minor.

## Risks
The driver bypasses watchdog core. The hardware watchdog cannot be disabled once enabled according to comments, so the software timer must continue pinging when appropriate. Timeout set ioctl accepts any integer without range validation. Release behavior is unusual: it deletes the timer when `expect_close` is false, so magic-close handling should be tested against intended semantics.

## Test/build signals
Build requires OF and miscdevice support. Runtime tests should verify OF mappings, firmware and bootstatus reads, timer ping policy for open/closed states, magic-close writes, timeout ioctl behavior, and cleanup unmapping.
