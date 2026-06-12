# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/adapter.h

## Purpose

`adapter.h` defines the shared in-memory model for the Chelsio SR-IOV VF Ethernet driver. It is the contract between the Linux-facing main driver, SGE data-path code, and VF hardware/firmware helper code: port state, queue state, interrupt layout, adapter-wide flags, register accessors, and cross-file function declarations all live here.

## Important APIs/Data Structures

- Capacity constants define the VF shape: `MAX_NPORTS`, `MAX_PORT_QSETS`, `MAX_ETH_QSETS`, MSI-X vector indexes, extra ingress queues, `MAX_INGQ`, and `MAX_EGRQ`.
- `struct port_info` represents one VF virtual interface/port, including `viid`, MAC filter index, RSS size, queue-set allocation, physical port identity, module/link state, and `struct link_config`.
- RX queue structures include `struct sge_fl` for free-list state, `struct pkt_gl` for gathered packet fragments, `rspq_handler_t`, `struct sge_rspq` for response queue/NAPI/interrupt state, `struct sge_eth_stats`, and `struct sge_eth_rxq`.
- TX queue structures include `struct tx_desc`, forward-declared `struct tx_sw_desc`, `struct sge_txq`, and `struct sge_eth_txq`.
- `struct sge` aggregates all Ethernet TX/RX queues, the firmware event queue, the MSI forwarded interrupt queue, timers, queue parameter arrays, decoded SGE settings, and absolute-to-relative queue reverse maps.
- `struct adapter` aggregates PCI mappings, device flags, firmware-discovered parameters, MSI-X vector descriptors, SGE resources, netdev pointers, debugfs root, locks, mailbox command log, and hashed MAC address list.
- Adapter flags include `CXGB4VF_FULL_INIT_DONE`, `CXGB4VF_USING_MSI`, `CXGB4VF_USING_MSIX`, `CXGB4VF_QUEUES_BOUND`, `CXGB4VF_ROOT_NO_RELAXED_ORDERING`, and `CXGB4VF_FW_OK`.
- Inline helpers include `t4_read_reg()`, `t4_write_reg()`, 64-bit register accessors, `port_name()`, `t4_os_set_hw_addr()`, `netdev2pinfo()`, `adap2pinfo()`, and `netdev2adap()`.
- Cross-file declarations include OS callbacks `t4vf_os_link_changed()`/`t4vf_os_portmod_changed()` and SGE/data-path functions such as `t4vf_sge_alloc_rxq()`, `t4vf_sge_alloc_eth_txq()`, `t4vf_free_sge_resources()`, `t4vf_eth_xmit()`, `t4vf_ethrx_handler()`, interrupt handlers, and SGE lifecycle functions.

## Control Flow

The header has limited executable control flow in inline helpers only. Its main flow is structural:

1. `cxgb4vf_main.c` allocates `struct adapter` and `struct net_device` instances.
2. Each netdev embeds `struct port_info`, linked back to the adapter.
3. Queue configuration fills `struct sge`, per-port `first_qset`/`nqsets`, and queue descriptors.
4. SGE allocation code fills response/free-list/TX queue IDs and ring metadata.
5. Runtime interrupt and NAPI paths use `sge_rspq.handler`, queue maps, and netdev pointers to route events.
6. Teardown paths free queues, VI state, debugfs state, mailbox log, and netdevs using the same aggregate objects.

## Dependencies

The header includes Linux networking, PCI, interrupt, spinlock, socket-buffer, and Ethernet headers. It also includes `../cxgb4/t4_hw.h` for common Chelsio hardware structures such as adapter parameters and link configuration. The declarations at the bottom depend on implementations from the object files listed in the Makefile: `cxgb4vf_main.o`, `t4vf_hw.o`, and `sge.o`.

## Integration Points

- `cxgb4vf_main.c` uses `adapter`, `port_info`, and SGE structures for PCI probe, netdev operations, ethtool operations, debugfs reporting, queue sizing, interrupt setup, and lifecycle management.
- SGE implementation code is expected to use queue structures and callback prototypes to allocate rings, process packets, transmit skbs, and handle interrupts.
- VF hardware helper code is expected to call `t4_read_reg()`/`t4_write_reg()` and the OS callbacks when firmware link/module events arrive.
- `EQ_MAP()` and `IQ_MAP()` connect firmware-reported absolute queue IDs back to driver queue structures.

## Risks

- Queue map indexing assumes absolute queue IDs lie in compact ranges relative to `egr_base` and `ingr_base`; wrong bases or resource limits can corrupt reverse lookup.
- Several queue fields are divided into frequently updated and write-once/infrequent areas, but the header itself does not enforce concurrency discipline.
- `adapter->port` is sized for `MAX_NPORTS` while firmware can report more VIs; callers must cap correctly.
- Register accessors directly offset from `adapter->regs`; invalid mappings or wrong register constants become MMIO faults or hardware misconfiguration.
- Cross-file declarations make this header a central coupling point; changes to queue structs or prototypes require synchronized changes in all linked objects.

## Test/Build Signals

- Build success of the `cxgb4vf` module verifies type/prototype consistency across the three objects listed by the Makefile.
- Sparse and lockdep can catch endian, pointer, and concurrency misuse in consumers of these structures.
- Runtime signals include successful probe/open/close, correct queue counts, functional RX/TX, interrupt delivery through MSI/MSI-X, and debugfs queue dumps that match allocated resources.
