# Research: sources/linux/drivers/staging/rtl8723bs/include/osdep_service_linux.h

## Purpose
Defines Linux-specific service wrappers and types for the driver, especially the lock-protected `__queue` abstraction and netdev private-data helpers.

## Important APIs/Data Structures
`struct __queue` combines a `list_head` and `spinlock_t`. The header maps driver lock/timer/memory idioms to Linux facilities and defines logging argument macros such as `NDEV_ARG`, `ADPT_ARG`, `FUNC_NDEV_FMT`, and `FUNC_ADPT_FMT`. `struct rtw_netdev_priv_indicator` tracks ownership of netdev private data. Allocation APIs include `rtw_alloc_etherdev_with_old_priv` and `rtw_alloc_etherdev`.

## Control Flow
Driver subsystems allocate queues, initialize their lists and locks, and pass them through TX, RX, station, command, and MLME code. Netdev allocation wraps Linux Ethernet device creation while preserving Realtek adapter private data layout.

## Dependencies
Depends on Linux kernel headers for `list_head`, `spinlock_t`, `net_device`, timers, completion, sk_buff, and process signaling. It is the Linux implementation side of `osdep_service.h`.

## Integration Points
Used by queue-heavy structures in `rtw_cmd.h`, `rtw_recv.h`, `rtw_xmit.h`, `sta_info.h`, and `rtw_mlme.h`. Netdev helpers integrate with `osdep_intf.h`.

## Risks
The queue abstraction exposes the lock directly, so callers can create inconsistent lock ordering. Netdev private-data reuse must match allocation/destructor expectations. Kernel API drift around netdev allocation or signal helpers can break builds.

## Test/Build Signals
Build against the target kernel is the primary signal. Runtime signals include stable queue operations under TX/RX load and correct netdev private data during open/close/remove.
