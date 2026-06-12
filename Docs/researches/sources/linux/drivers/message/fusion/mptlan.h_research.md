# Research: sources/linux/drivers/message/fusion/mptlan.h

## Purpose

`mptlan.h` is the private header for the Fusion MPT LAN-over-Fibre-Channel driver. It gathers kernel networking and adapter includes, sets module metadata, defines LAN queue/MTU/addressing/resource constants, controls local LAN debug macros, and provides helper macros for converting a `net_device` to the driver's private state and adapter/netdev names.

## Important APIs and Data Structures

- `LANAME` and `LANVER` define the module display name and version.
- `MPT_LAN_MAX_BUCKETS_OUT`, `MPT_LAN_BUCKET_THRESH`, and `MPT_LAN_BUCKETS_REMAIN_MISMATCH_THRESH` tune receive bucket posting and mismatch recovery.
- `MPT_LAN_RX_COPYBREAK` controls whether received data is copied to a smaller skb or delivered using the posted receive skb.
- `MPT_LAN_TX_TIMEOUT` and `MPT_TX_MAX_OUT_LIM` set netdev timeout and transmit queue context limits.
- `MPT_LAN_MIN_MTU`, `MPT_LAN_MAX_MTU`, and `MPT_LAN_MTU` encode the supported RFC2625 MTU range and default MTU.
- `MPT_LAN_NAA_RFC2625` and `MPT_LAN_NAA_QLOGIC` identify address formats used in transaction details.
- `MPT_LAN_RESOURCE_FLAG_RETURN_POSTED_BUCKETS` and `MPT_LAN_RESOURCE_FLAG_RETURN_PEND_TRANSMITS` define reset/suspend resource-return flags.
- `dioprintk` and `dlprintk` compile to `printk` or `no_printk` based on local LAN debug defines.
- `NETDEV_TO_LANPRIV_PTR`, `NETDEV_PTR_TO_IOC_NAME_s`, and `IOC_AND_NETDEV_NAMES_s_s` are convenience macros used throughout `mptlan.c`.

## Control Flow

This header has no runtime control flow. At compile time it pulls in `mptbase.h` after setting `MODULEAUTHOR`, so the LAN driver receives the shared MPT adapter contract and version. Its constants directly influence `mptlan.c` open, transmit, receive-post, receive-completion, reset, and netdev registration behavior.

## Dependencies

The header depends on Linux module, netdevice, errno, FC device, skbuff, ARP, init, kernel/printk, slab, spinlock, workqueue, delay, user-access, and I/O headers. It depends on `mptbase.h`, which in turn brings in the Fusion MPI definitions. The `NETDEV_TO_LANPRIV_PTR` macro assumes `struct mpt_lan_priv` is defined by the including C file before use.

## Integration Points

- `mptlan.c` includes this header first and relies on every constant and helper macro defined here.
- `mptbase.h` integration provides `MPT_ADAPTER`, base registration APIs, MPI LAN definitions, and the common driver version string.
- Linux netdev code consumes the MTU and timeout constants through fields initialized in `mpt_register_lan_device()`.
- Debug builds can define `MPT_LAN_IO_DEBUG` or `MPT_LAN_DEBUG` before this header's macro checks to enable local logging.

## Risks

- Bucket and transmit limits are tightly coupled to firmware queue capacity; increasing them beyond IOC facts can cause resource exhaustion.
- The default MTU is large compared with Ethernet defaults and must match FC/IP expectations and receive bucket sizing.
- Helper macros dereference netdev private state and adapter pointers, so they are unsafe before registration/private initialization or after teardown.
- Local debug macros differ from the base `mptdebug.h` category system, so LAN logging is controlled separately.

## Test and Build Signals

- Build coverage should include module and built-in configurations to verify `MODULE_AUTHOR`/`MODULE_DESCRIPTION` guards and include ordering.
- Runtime signals include netdev registration with min/max/default MTU from this header, tx timeout behavior at `MPT_LAN_TX_TIMEOUT`, and receive copybreak behavior at `MPT_LAN_RX_COPYBREAK`.
- Debug tests can compile with `MPT_LAN_IO_DEBUG` or `MPT_LAN_DEBUG` to confirm `dioprintk` and `dlprintk` sites emit output.
