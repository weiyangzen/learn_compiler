# Research: sources/linux/drivers/net/ppp/ppp_generic.c

## Purpose
This file is the generic PPP core. It provides the `/dev/ppp` character device, PPP net_device implementation, per-net namespace unit and channel registries, PPP channel API used by lower transports, packet transmit/receive processing, compression control, optional filtering, optional multilink, and rtnetlink creation of PPP interfaces.

## Important APIs/Data Structures
- `struct ppp_file` represents an attached `/dev/ppp` file as either an interface or channel endpoint with transmit/receive queues, wait queue, refcount, header room, index, and dead flag.
- `struct ppp` is one PPP network unit and bundle: channel list, locks, MRU, flags, compression state, VJ state, netdev pointer, network-protocol modes, per-CPU recursion tracking, and optional multilink/filter state.
- `struct channel` wraps a public `struct ppp_channel`, tracks generic PPP attachment, namespace, queues, bridge peer, locks, and multilink metadata.
- `struct ppp_net` stores per-net namespace IDR and channel lists.
- Exported channel APIs include `ppp_register_channel`, `ppp_register_net_channel`, `ppp_unregister_channel`, `ppp_input`, `ppp_input_error`, `ppp_output_wakeup`, `ppp_register_compressor`, and `ppp_unregister_compressor`.
- `ppp_device_fops`, `ppp_netdev_ops`, and `ppp_link_ops` define the char-device, netdev, and rtnetlink surfaces.

## Control Flow
Module init registers per-net state, char major 108, class `ppp`, rtnetlink link kind `ppp`, and creates `/dev/ppp`. A userspace controller opens `/dev/ppp`, creates or attaches to a unit using ioctls or rtnetlink, obtains channel indices from lower drivers, and connects channels to units.

Transmit can originate from netdev `ndo_start_xmit` or `/dev/ppp` writes. The core adds or expects PPP protocol headers, applies network-protocol modes, optional filters, VJ compression, CCP compressor state, demand-mode loopback, and then sends through the first channel or multilink fragmentation. Channel backpressure queues skbs and resumes through `ppp_output_wakeup()`.

Receive originates from a lower channel calling `ppp_input()`. The core optionally bridges the frame to another channel, decompresses compressed protocol fields, queues control frames to pppd, or delivers data frames to a connected PPP unit. Unit receive handles optional CCP decompression, VJ decompression, CCP state peeking, filters, netdev stats, and finally hands network packets to `netif_rx()`. With multilink enabled, MP fragments are ordered and reconstructed before normal receive processing.

Compression is controlled by `PPPIOCSCOMPRESS` and CCP packets. `ppp_set_compress()` finds or requests a compressor module, allocates state, and installs transmit or receive compressor state. `ppp_ccp_peek()` starts, stops, or resets compression based on CCP ConfReq, ConfAck, TermReq, TermAck, and ResetAck packets.

## Dependencies
- Network core, rtnetlink, per-net namespace infrastructure, character device registration, skb queues, IDR, RCU, locks, refcounts, and wait queues.
- PPP public headers for protocol constants, ioctls, channels, and compressor ABI.
- Optional `CONFIG_PPP_FILTER` depends on classic BPF program creation and execution.
- Optional `CONFIG_PPP_MULTILINK` compiles multilink fragmentation and reconstruction paths.
- VJ header compression uses `net/slhc_vj.h`.

## Integration Points
- Lower channel drivers such as `ppp_async.c` and `ppp_synctty.c` register `struct ppp_channel` objects and call `ppp_input()`/`ppp_output_wakeup()`.
- Compressor modules such as BSD-Compress, Deflate, and MPPE register `struct compressor` entries and are autoloaded by `try_then_request_module()`.
- pppd uses `/dev/ppp` ioctls to create units, attach files, connect channels, configure compression, set flags, set MRU/MRRU, control network protocol modes, and read control packets.
- The netdev interface exposes PPP data packets to the kernel networking stack and private ioctls for PPP stats, compression stats, and version.

## Risks
- Lock ordering is complex: `channel.upl -> ppp.wlock -> ppp.rlock -> channel.downl`; bridge, unregister, and connect paths rely on RCU and refcounts.
- Recursive transmit is detected with per-CPU ownership state; regressions can recurse through channel callbacks.
- Compressor state transitions depend on both ioctls and observed CCP packets; wrong state bits can send uncompressed traffic when compression is required or keep decompression in fatal-error state.
- Multilink fragment queues can drop or reorder data if sequence-window handling is wrong.
- Queue length caps prevent unbounded memory use but drop old control frames under load.
- Rtnetlink creation uses `mutex_trylock()` to avoid lock inversion, so user space can see `-EBUSY`.

## Test/Build Signals
- Build coverage should include base PPP, filter-enabled, multilink-enabled, compat ioctl, and compressor-module configurations.
- Runtime signals include successful char device, class, rtnetlink, and `/dev/ppp` registration; valid unit/channel indices; and clean namespace teardown with no remaining units or channels.
- Functional tests should cover `/dev/ppp` create/attach/connect/disconnect, channel bridge/unbridge, netdev transmit/receive, CCP compressor negotiation and reset, VJ compression, BPF filters, demand-mode loopback, multilink fragmentation/reconstruction, and close/unregister races.
