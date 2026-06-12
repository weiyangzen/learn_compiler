# Research: sources/linux/drivers/infiniband/hw/hfi1/driver.c

## Purpose

This file implements central HFI1 driver runtime behavior: module parameters, capability mask management, PCI lookup, active-unit counting, receive interrupt processing, packet setup and dispatch, ECN/CNP handling, MTU and LID updates, LED override control, device reset, and receive queue debug dumping.

## Important APIs/Data Structures

- Module globals include `hfi1_mutex`, `hfi1_max_mtu`, `hfi1_cu`, `hfi1_cap_mask`, and `hfi1_stats`.
- Receive path structures include `struct hfi1_packet` from driver headers and local `struct ps_mdata` for receive queue prescan iteration.
- Public receive handlers include `handle_receive_interrupt()`, `handle_receive_interrupt_nodma_rtail()`, `handle_receive_interrupt_dma_rtail()`, `handle_receive_interrupt_napi_fp()`, and `handle_receive_interrupt_napi_sp()`.
- Packet dispatch tables are `normal_rhf_rcv_functions[]` and `netdev_rhf_rcv_functions[]`.
- Other exported driver helpers include `get_pci_dev()`, `hfi1_count_active_units()`, `hfi1_rcvbuf_validate()`, `hfi1_process_ecn_slowpath()`, `set_all_slowpath()`, `receive_interrupt_work()`, `mtu_to_enum()`, `enum_to_mtu()`, `set_mtu()`, `hfi1_set_lid()`, LED override helpers, `hfi1_reset_device()`, `handle_eflags()`, and `seqfile_dump_rcd()`.

## Control Flow

- Capability module parameter writes enter `hfi1_caps_set()`, parse the new mask, limit changes after locking, reject reserved user bits, and mirror required kernel capabilities into user capability policy.
- Receive handling starts by initializing a packet from the current receive header queue head and RHF. Handlers then loop until budget, sequence, or tail conditions indicate completion.
- Each packet is decoded with RHF helpers, optional eager buffer access is resolved, and the context's receive-function table dispatches to expected, eager, IB, error, bypass, or invalid handlers.
- Slow paths can prescan RX queues for ECN bits, process QP response work, switch contexts back to fast handlers, and transition ARMED links to ACTIVE by queueing `receive_interrupt_work()`.
- Packet setup functions validate 9B IB headers or 16B bypass headers, fill commonly used packet fields, and drop malformed or unsupported packets.
- Reset flow validates unit presence and no open user contexts, shuts down LEDs and SDMA, resets CPU counters, and re-runs `hfi1_init()`.

## Dependencies

- Linux kernel PCI, IO, module parameter, netdevice, vmalloc, prefetch, and RDMA verbs APIs.
- HFI1 internal headers: `hfi.h`, `trace.h`, `qp.h`, `sdma.h`, `debugfs.h`, `fault.h`, `ipoib.h`, and `netdev.h`.
- RDMA VT QP lookup/state helpers, CNP/BECN handlers, KDeth receive handlers, IPoIB helpers, link state and CSR helpers, and counter APIs implemented elsewhere in the HFI1 subsystem.

## Integration Points

- Interrupt code calls the receive handlers and switches between slow and fast receive paths.
- Verbs and RDMA VT receive code consume fully populated `struct hfi1_packet` objects through `hfi1_ib_rcv()`, `hfi1_16B_rcv()`, and KDeth handlers.
- Netdev/IPoIB contexts use `netdev_rhf_rcv_functions[]` to funnel 9B IB packets into SKB creation and `netif_receive_skb()`.
- Debugfs uses `seqfile_dump_rcd()` for receive context inspection.
- Module parameters expose max MTU, credit units, and capability mask configuration.

## Risks

- Receive processing is performance-critical and assumes RHF receive type indexes are valid for table dispatch.
- Header and eager-buffer length arithmetic must stay consistent with hardware queue layout; mistakes can cause out-of-bounds reads, bad prefetch ranges, or packet drops.
- Slow/fast path transitions and ARMED-to-ACTIVE workqueue scheduling cross interrupt and process context boundaries.
- Fault injection can suppress packets and errors, so debugging must account for debugfs fault state.
- Reset is blocked only by driver-visible user context accounting; incorrect accounting could allow reset during active use.

## Test/Build Signals

- Build signal includes module parameter registration and references to many HFI1 internal helpers.
- Runtime signals include receive interrupt progress, lack of sequence drops, correct packet counters, stable IPoIB receive, ECN/CNP behavior, link activation after non-SC15 traffic, MTU changes, LED override behavior, and successful device reset only when idle.
- Debugfs `rcds`, opcode stats, and driver stats provide useful receive-path evidence.
