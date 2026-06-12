# Research: sources/linux/arch/um/drivers/vector_kern.c

## Purpose
High-performance UML vector network driver core. It parses vector interface specs, allocates netdevices, opens transport fds, manages NAPI RX/TX queues, exposes ethtool controls, and supports mconsole runtime add/remove.

## Important APIs/data structures
Important structures are `vector_cmd_line_arg` and `vector_device`; key runtime routines include `vector_eth_configure`, `vector_net_open`, `vector_net_close`, `vector_net_start_xmit`, `vector_poll`, `vector_mmsg_rx`, `vector_legacy_rx`, `writev_tx`, `create_queue`, `prep_skb`, `vector_config`, and `vector_remove`.

## Control flow
Command-line `vecN:` entries are first stored as opaque strings, then parsed at late init and turned into registered `vecN` netdevices. Open allocates transport-specific state, RX/TX queues or fallback buffers, requests fd-backed IRQs, attaches optional BPF, and starts NAPI. TX uses either packet-at-a-time `writev` or queued `sendmmsg`; RX uses `recvmmsg` with prebuilt skb vectors when enabled, otherwise a legacy `recvmsg` path. mconsole can create or remove devices dynamically as long as a device is not open.

## Dependencies
Depends on `vector_kern.h`, transport builders in `vector_transports.c`, user-side socket helpers in `vector_user.h` implementations, `mconsole_kern.h`, UML fd IRQ support, and Linux netdevice/NAPI/ethtool infrastructure.

## Integration points
This file is the runtime core for `CONFIG_UML_NET_VECTOR`. It integrates with Kconfig defaults only indirectly through command-line and mconsole configuration strings.

## Risks
There is substantial concurrency and lifecycle complexity: queue head/tail locks, NAPI rescheduling, coalescing timers, shared IRQ space rotation, optional BPF attach/detach, and open/close cleanup must all line up. Host transport errors are collapsed into `vp->in_error`, which can stop traffic abruptly.

## Test/build signals
Signals are successful registration of `vecN` devices, working packet RX/TX on the chosen transport, meaningful ethtool stats and coalesce settings, and clean runtime add/remove via mconsole.
