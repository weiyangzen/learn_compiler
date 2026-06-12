# Research: sources/linux/drivers/net/wireless/ath/wil6210/main.c

## Purpose

`main.c` contains the wil6210 core lifecycle: module parameters, memory access helpers, ring setup/teardown, disconnect handling, firmware recovery, private-state initialization, target reset and firmware loading, firmware/bootloader information collection, scan abort, power-save updates, interface up/down, HALP voting, and TX/RX ops selection.

## Important APIs and Data Structures

- Module parameters include `debug_fw`, `no_fw_recovery`, `rx_ring_overflow_thrsh`, `mtu_max`, `rx_ring_order`, `tx_ring_order`, `bcast_ring_order`, and `oob_mode`.
- IO helpers `wil_memcpy_fromio_32()`, `wil_memcpy_toio_32()`, `wil_mem_access_lock()`, and `wil_mem_access_unlock()` guard and perform aligned device memory access.
- Lifecycle APIs include `wil_priv_init()`, `wil_priv_deinit()`, `wil_reset()`, `wil_up()`, `__wil_up()`, `wil_down()`, and `__wil_down()`.
- Connection APIs include `wil6210_disconnect()`, `wil6210_disconnect_complete()`, `wil_disconnect_worker()`, `wil_find_cid()`, broadcast ring init/fini, and per-CID TX ring init.
- Recovery APIs include `wil_fw_error_recovery()`, `wil_set_recovery_state()`, and `wil_is_recovery_blocked()`.
- Hardware helpers include bootloader halt/freeze logic, target reset, firmware-ready wait, board-file selection, firmware capability refresh, and HALP vote/unvote.

## Control Flow

Bring-up enters `wil_up()`, locks the core mutex, calls `__wil_up()`, performs `wil_reset(..., true)`, initializes RX/TX rings through `txrx_ops`, configures netdevice type, sets the MAC address through WMI, enables NAPI, and requests bus bandwidth. Shutdown enters `wil_down()`, marks recovery idle, disables NAPI/IRQs, stops P2P and scans, then resets without loading firmware. `wil_reset()` is the central path: it aborts scans, disconnects VIFs, stops broadcast rings, disables LED, locks device memory and WMI, masks IRQs, flushes WMI/service work, resets the target, reloads firmware/board if requested, releases CPU, waits for firmware ready, verifies WMI echo, configures interrupt moderation, restores VIFs, updates power-save, and notifies the platform.

## Dependencies

The file depends on WMI command helpers, firmware loader functions, TX/RX ops, cfg80211 state, netdevice state, workqueues, completions, mutexes, register access macros, platform operations, and status bits in `wil6210_priv`. It relies on `interrupt.c` for masking and HALP register operations and on `pm.c`/`pcie_bus.c` for suspend-driven lifecycle transitions.

## Integration Points

`netdev.c` invokes `wil_up()` and `wil_down()` from netdevice open/stop. `pcie_bus.c` initializes private state, handles WMI-only firmware loading, and delegates suspend/resume to functions that converge on these lifecycle paths. `interrupt.c` schedules firmware recovery and depends on reset status bits. `debugfs.c` exposes recovery state, firmware version/capabilities, and many fields initialized here.

## Risks

Reset ordering is the highest-risk area because it touches IRQs, NAPI, WMI, firmware CPU state, memory locks, workqueues, VIF state, and platform callbacks. Early returns inside `wil_reset()` must release `mem_lock` and clear resetting state; paths around secured boot and firmware load are especially sensitive. Module parameters can alter ring sizes, MTU, firmware reset behavior, and recovery policy, so validation prevents unsupported values. Recovery can be blocked by active resets or explicit debugfs/user policy.

## Test and Build Signals

Build signals include all status bits, register constants, firmware names, and TX/RX ops declarations resolving. Runtime signals include successful probe-time reset, interface up/down cycles, firmware reload and board selection, WMI echo success, scan abort completion, disconnect cleanup, automatic firmware recovery, HALP vote timeouts or completions, and no NAPI scheduling while reset status is set.
