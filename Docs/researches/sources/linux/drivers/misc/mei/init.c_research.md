# Research: sources/linux/drivers/misc/mei/init.c

## Purpose
`init.c` implements shared MEI device lifecycle management. It initializes `struct mei_device`, starts and restarts the link, resets hardware and software state, stops devices, manages reset work, formats state/status strings, and checks write-idle conditions for power management.

## Important APIs/Data Structures
Exported APIs include `mei_dev_state_str()`, `mei_pg_state_str()`, `mei_fw_status2str()`, `mei_cancel_work()`, `mei_reset()`, `mei_start()`, `mei_restart()`, `mei_stop()`, `mei_write_is_idle()`, and `mei_device_init()`. It manipulates `dev_state`, `hbm_state`, reset counters, wait queues, delayed timer work, reset work, bus rescan work, file/client lists, write/control queues, host client bitmap, timeout values, and hardware ops from `struct mei_hw_ops`.

## Control Flow
`mei_device_init()` prepares locks, lists, wait queues, work items, reserved host address zero, default states, and timeout values. `mei_start()` clears interrupts, runs hardware config, repeatedly resets until successful, waits for HBM start, and verifies negotiated HBM support. `mei_reset()` clears interrupts, idles HBM, enters reset state, limits consecutive resets, calls hardware reset/start hooks, disconnects clients, resets HBM bookkeeping, and sends HBM start. `mei_restart()` handles resume by resetting from `MEI_DEV_POWER_UP`. `mei_stop()` powers down bus devices, cancels work, synchronizes IRQs, resets, and marks the device disabled.

## Dependencies
The file depends on `mei_dev.h`, `hbm.h`, and `client.h`. It calls hardware abstraction helpers such as `mei_hw_reset()`, `mei_hw_start()`, `mei_hw_config()`, `mei_clear_interrupts()`, and `mei_synchronize_irq()`, plus HBM and client cleanup helpers.

## Integration Points
Hardware backends call `mei_device_init()` when allocating devices. PCI/platform drivers call `mei_start()`, `mei_restart()`, and `mei_stop()` around probe, resume, and remove/shutdown. `main.c` uses `mei_dev_state_str()` for sysfs and `mei_set_devstate()` from its side of the lifecycle.

## Risks
Reset behavior is central and can loop until `MEI_MAX_CONSEC_RESET` disables the device. The state machine mixes hardware state, HBM state, and client cleanup; missing a state transition can strand waiters or clients. `mei_reset()` intentionally cleans software state even after hardware reset failure except during power-up/initializing cases, so callers must expect disconnected clients.

## Test/Build Signals
Runtime signals include successful `mei_start()` reaching enabled clients, no repeated reset work, clean stop/remove, successful resume through `mei_restart()`, correct `dev_state` sysfs transitions, and no HBM start timeout. Build signals are exported lifecycle symbols resolving for hardware drivers.
