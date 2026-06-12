# Research: sources/linux/drivers/s390/net/qeth_core_main.c

## Purpose

`qeth_core_main.c` implements the common qeth core for s390 OSA, OSM, OSX, and IQD/HiperSockets network devices. It owns device probing, ccwgroup/CCW channel lifecycle, MPC and IPA control exchanges, QDIO queue allocation and activation, NAPI RX/TX processing, recovery, hardware offload negotiation, statistics, debug infrastructure, and exports shared services used by layer 2 and layer 3 qeth modules.

## Important APIs/Data Structures

- `qeth_dbf[]` defines driver-wide s390 debug feature areas for setup, messages, and control frames. Per-card debug areas are managed through `qeth_add_dbf_entry()` and `qeth_clear_dbf_list()`.
- `qeth_alloc_card()`, `qeth_setup_card()`, and `qeth_alloc_netdev()` create the core `struct qeth_card`, initialize locks/workqueues/hash tables/QDIO defaults, attach CCW devices, create debugfs entries, and allocate an Ethernet or HiperSockets `net_device`.
- Control I/O uses `qeth_alloc_cmd()`, `qeth_send_control_data()`, `qeth_issue_next_read()`, `qeth_issue_next_read_cb()`, and reply match functions to serialize writes, keep a standing read active, and match asynchronous replies to pending command buffers.
- MPC setup is implemented by IDX activation and CM/ULP/DM commands: `qeth_idx_activate_read_channel()`, `qeth_idx_activate_write_channel()`, `qeth_cm_enable()`, `qeth_cm_setup()`, `qeth_ulp_enable()`, `qeth_ulp_setup()`, and `qeth_dm_act()`.
- IPA command helpers include `qeth_ipa_alloc_cmd()`, `qeth_send_ipa_cmd()`, `qeth_get_adapter_cmd()`, `qeth_get_setassparms_cmd()`, `qeth_send_simple_setassparms_prot()`, and diagnostic helpers such as `qeth_get_diag_cmd()` and `qeth_hw_trap()`.
- QDIO data structures are allocated and activated through `qeth_alloc_qdio_queues()`, `qeth_qdio_establish()`, `qeth_qdio_activate()`, `qeth_init_qdio_queues()`, and torn down via `qeth_qdio_clear_card()` and `qeth_free_qdio_queues()`.
- RX/TX data paths are centered on `qeth_poll()`, `qeth_rx_poll()`, `qeth_extract_skb()`, `qeth_receive_skb()`, `qeth_xmit()`, `qeth_fill_buffer()`, `qeth_flush_buffers()`, and `qeth_tx_poll()`.
- Netdev-facing exports include `qeth_open()`, `qeth_stop()`, `qeth_tx_timeout()`, queue selection, feature negotiation, `qeth_get_stats64()`, ioctl handlers, and discipline setup/removal.

## Control Flow

- Module initialization creates debugfs root state, registers debug views, registers the qeth root device, creates slab caches for hardware headers/out buffers/QAOBs, and registers both the CCW driver and ccwgroup driver. Exit unregisters the drivers, frees caches, clears debug entries, and removes debugfs state.
- Probe runs through `qeth_core_probe_device()`. It allocates a card, attaches a per-card debug area, initializes defaults, allocates a netdev and inbound QDIO queue, detects channel-path capabilities, optionally enforces a layer discipline, and exposes qeth device groups.
- Bringing a card online calls `qeth_hardsetup_card()`: clear old QDIO/channel state, start read/write/data channels, read configuration data, initialize tokens and sequence numbers, activate read/write IDX, perform MPC initialization, start LAN, query IPA assists, query adapter and diagnostic assists, arm hardware traps if configured, set isolation, initialize link info, and prime QDIO queues.
- `qeth_send_control_data()` is the generic command path. It waits for exclusive channel ownership, finalizes sequence numbers, queues the command in `cmd_waiter_list`, starts the CCW, waits for completion, handles timeout/interruption, and lets the standing read path deliver replies through callbacks.
- `qeth_issue_next_read_cb()` processes each control reply or unsolicited IPA event. It validates IDX state, identifies IPA payloads, handles STOPLAN/STARTLAN/address/bridge events, matches replies to pending commands by the request's `match()` callback, invokes reply callbacks, acknowledges PDU sequence numbers, and reissues the next read.
- The RX NAPI path inspects completed input buffers, parses qeth layer 2 or layer 3 headers, builds linear or fragmented SKBs, rebuilds L3 Ethernet headers when needed, applies checksum status, sends packets to GRO, and refills QDIO input buffers in batches.
- The TX path adds a qeth hardware or TSO header, maps linear data and page frags into SBAL elements, uses IQD bulk/coalescing or OSA packing, flushes buffers to QDIO, completes buffers from output or completion queues, wakes stopped netdev queues, and frees SKBs/header-cache objects.
- Recovery is scheduled by `qeth_schedule_recovery()`, started by `qeth_start_kernel_thread()`, and executed in `qeth_do_reset()`, which takes the current discipline offline and online again or sets the ccwgroup offline if recovery fails.

## Dependencies

- qeth protocol definitions and shared structs from `qeth_core.h` and `qeth_core_mpc.h`.
- s390 channel and QDIO subsystems: CCW device start/halt/clear/offline/online, IRQ handlers, CIW read-configuration commands, channel path descriptors, QDIO allocation/establish/activate/shutdown, input/output queue inspection, and QAOB completion queues.
- Linux networking core: `net_device`, NAPI, GRO, SKB allocation/frags, netdev queues, VLAN feature checks, checksum and TSO feature flags, traffic classes, ethtool linkage, rtnl stats, MII ioctl conventions, and carrier state.
- s390-specific services: debug feature, EBCDIC conversion, `diag26c`, `cpcmd`, STSI sysinfo, service-level reporting, and CHPID/CCW identity helpers.
- Kernel infrastructure: workqueues, kthreads, timers, wait queues, completions, spinlocks, mutexes, atomics, RCU hash tables, slab caches, debugfs, sysfs driver attributes, uaccess, and vmalloc.

## Integration Points

- Layer 2 and layer 3 modules are loaded through `qeth_setup_discipline()` and integrate via `struct qeth_discipline`. They supply netdev behavior and consume exported IPA/TX/feature helpers.
- The ccwgroup driver named `qeth` provides probe/remove/online/offline/shutdown hooks and a writable `group` driver attribute that creates grouped read/write/data CCW devices.
- The CCW driver matches qeth device IDs and dispatches channel interrupts to `qeth_irq()`.
- Userspace integration appears through netdev registration handled by the layer modules, MII and private ioctls, sysfs groups, debugfs `qeth/<device>/local_addrs`, debug feature traces, ethtool ops, and uevents on online/offline transitions.
- Hardware integration depends on a strict sequence of IDX, MPC, IPA, QDIO, STARTLAN, and assist-query commands before traffic can flow.

## Risks

- Control command lifetime is delicate: command buffers are refcounted across caller, CCW completion, standing-read callbacks, timeout cleanup, and cancellation. A missed `qeth_get_cmd()` or `qeth_put_cmd()` would be high impact.
- The command wait list and reply callback path are asynchronous. Timeouts, late replies, and unsolicited events must coordinate through locks and completions without waking the wrong waiter.
- Online/offline and recovery paths touch channels, QDIO state, NAPI, workqueues, queues, features, traps, and discipline hooks. Partial failure can leave hardware active unless unwinds stay consistent.
- TX mapping must fit one SKB into available SBAL elements. Header push/cache fallback, TSO protocol-header copying, linearization, packing, IQD bulk, QAOB pending buffers, and queue stop/wake races are all subtle.
- RX parsing trusts firmware-provided qeth headers enough to walk SBAL elements; malformed lengths or unexpected header types must drop safely without leaking pool entries or SKBs.
- Feature negotiation alters hardware state through IPA commands. If enabling checksum or TSO partially succeeds, fallback commands must turn the assist off and restore netdev feature state.
- Completion Queue support changes both RX buffer policy and TX completion behavior. IQD pending QAOB handling can temporarily replace queue buffers and keep old buffers on `pending_bufs`.

## Test/Build Signals

- Build signal: this file must compile into the qeth core module with exported symbols resolved by qeth layer modules and with the CCW/QDIO/s390 headers available.
- Probe signal: `ccw_driver_register()` and `ccwgroup_driver_register()` must succeed, and grouped qeth devices should probe without leaking the reference acquired by `get_device()`.
- Online signal: a successful bring-up logs status after IDX/MPC/QDIO/STARTLAN and emits a `KOBJ_CHANGE` uevent. Failure paths log hardsetup errors and should leave channels/QDIO stopped.
- Data-path signal: RX NAPI should refill buffers and increment RX stats; TX should complete SKBs, update per-queue stats, and wake queues after buffer completion.
- Recovery signal: link errors, QDIO errors, TX timeout, or IPA timeouts should start `qeth_recover` and either restore the device or mark the ccwgroup offline.
- Feature signal: enabling/disabling checksum, TSO, RX checksum, VLAN filter restoration, isolation, promisc, SNMP, OAT, and hardware trap commands exercises IPA helper correctness.
