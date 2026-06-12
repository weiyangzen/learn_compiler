# Research: sources/linux/drivers/s390/net/qeth_core.h

## Purpose

`qeth_core.h` is the shared private header for the s390 qeth Ethernet/HiperSockets driver family. It defines the core runtime model that is consumed by the common driver implementation and by the layer-specific qeth modules: card state, CCW channels, QDIO queues, MPC/IPA command buffers, hardware headers, statistics, options, exported helpers, and discipline callbacks.

## Important APIs/Data Structures

- Debug support is standardized through `enum qeth_dbf_names`, `struct qeth_dbf_info`, and macros such as `QETH_DBF_TEXT()`, `QETH_DBF_MESSAGE()`, `QETH_CARD_TEXT()`, and `QETH_CARD_HEX()`.
- Hardware transmit headers are represented by `struct qeth_hdr_layer2`, `struct qeth_hdr_layer3`, `struct qeth_hdr`, `struct qeth_hdr_ext_tso`, and `struct qeth_hdr_tso`, with flags for VLAN, checksum, UDP, cast type, and TSO framing.
- QDIO state is modeled by `struct qeth_qdio_info`, `struct qeth_qdio_q`, `struct qeth_qdio_buffer`, `struct qeth_qdio_out_q`, and `struct qeth_qdio_out_buffer`. These track inbound pools, outbound SBALs, completion state, timers, NAPI instances, packing, coalescing, and queue statistics.
- `struct qeth_card` is the central object. It owns CCW channels, `net_device`, tokens, sequence numbers, card options, discipline hooks, workqueues, command waiter list, IP/local-address state, QDIO queues, NAPI state, locks, debugfs state, and service-level reporting.
- `struct qeth_cmd_buffer` wraps control I/O buffers with a completion, refcount, channel pointer, reply callback, finalizer, match function, CCW storage, timeout, and return code.
- `struct qeth_discipline` is the contract for layer-specific drivers, with setup/remove, online/offline, and control-event hooks.
- Exported prototypes include command helpers (`qeth_ipa_alloc_cmd()`, `qeth_send_ipa_cmd()`, `qeth_get_setassparms_cmd()`), lifecycle helpers (`qeth_set_online()`, `qeth_set_offline()`, `qeth_setup_discipline()`), TX/RX hooks (`qeth_xmit()`, `qeth_poll()`), netdev feature hooks, ioctl handlers, queue selection, and statistics collection.

## Control Flow

- Inline helpers convert low-level state into driver decisions: device IDs from CCW devices, whether hardware is reachable, whether TX IRQs are used, whether a queue is full/empty, which IQD queue maps to multicast, and how many QDIO elements are needed for an address range.
- Transmit setup starts from a layer module building a qeth hardware header and then calling `qeth_xmit()`. The header definitions and checksum helpers in this file describe the exact metadata placed before each packet.
- Receive parsing depends on the same header definitions. Layer 2 and layer 3 packet identifiers, cast flags, VLAN flags, and checksum flags drive frame reconstruction in the core implementation.
- Control-plane traffic is abstracted as `qeth_cmd_buffer` objects. Callers allocate IPA or MPC commands, fill protocol-specific payloads, send them, and receive replies through callbacks declared here.
- Discipline selection is deliberately externalized. The core card object holds a `struct qeth_discipline *`, while layer-specific modules provide the concrete `qeth_l2_discipline` or `qeth_l3_discipline`.

## Dependencies

- Kernel networking types and helpers: `net_device`, `sk_buff`, VLAN helpers, IP/IPv6 routing, TCP, NAPI, traffic classes, feature flags, and rtnetlink statistics.
- s390 channel/QDIO infrastructure: `ccw_device`, `ccwgroup_device`, `qdio_buffer`, `qaob`, debug feature support, and service-level reporting.
- The MPC/IPA wire protocol declarations from `qeth_core_mpc.h`.
- Kernel concurrency and memory primitives: spinlocks, mutexes, completions, wait queues, workqueues, timers, RCU hash tables, refcounts, and list heads.

## Integration Points

- `qeth_core_main.c` implements most prototypes and consumes nearly every structure in this header.
- Layer modules integrate through the discipline interface and exported helpers, especially for netdev setup, control-event handling, IPA commands, feature toggling, and transmit.
- Sysfs, ethtool, ioctl, and netdev operations connect indirectly through exported `qeth_dev_groups`, `qeth_ethtool_ops`, `qeth_do_ioctl()`, and netdev feature/stat hooks.
- Hardware and firmware integration runs through CCW channels and QDIO queues stored in `struct qeth_card`.

## Risks

- The structures are shared across core and layer modules; field changes can silently break module ABI expectations inside the driver family.
- Packed hardware header and IPA/QDIO layout fields must remain byte-accurate. Alignment or endian mistakes affect on-wire frames and firmware command parsing.
- Queue state uses atomics, spinlocks, NAPI, timers, and hardware callbacks. Misunderstanding ownership of `QETH_QDIO_BUF_EMPTY` versus `QETH_QDIO_BUF_PRIMED` can create leaks, double frees, or stuck TX queues.
- `struct qeth_card` mixes lifecycle, hardware, network, and recovery state. Any user of this header must respect the core locking and online/offline sequencing.
- Local-address caches are RCU-protected and used to restrict offloads for local next hops, so stale or unsynchronized access can cause invalid offload decisions.

## Test/Build Signals

- Build signal: the header must compile with `qeth_core_main.c`, `qeth_core_mpc.c`, and the layer-specific qeth modules that consume exported prototypes and shared structures.
- Runtime signal: successful qeth device probing requires coherent `struct qeth_card`, channel, command, and QDIO definitions.
- Data-path signal: RX/TX packets exercise `struct qeth_hdr*`, queue state, buffer-pool accounting, and statistics fields.
- Feature signal: toggling checksum, TSO, VLAN, completion queue, bridge-port, VNICC, and adapter-parameter features validates the declared command and capability structures.
