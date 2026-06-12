# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/ixgbevf_main.c

## Purpose
`ixgbevf_main.c` is the Linux PCI/netdev driver body for Intel 10 GbE virtual functions. It binds supported VF PCI IDs, allocates the `net_device` and private adapter state, configures queue/interrupt resources, runs the Tx/Rx/NAPI data paths, handles XDP, and coordinates reset, suspend/resume, removal, watchdog, and PCI error recovery.

## Important APIs/Data Structures
- PCI/module surfaces: `ixgbevf_pci_tbl`, `ixgbevf_driver`, `ixgbevf_init_module()`, `ixgbevf_exit_module()`, `ixgbevf_probe()`, `ixgbevf_remove()`.
- Netdev operations: `ixgbevf_netdev_ops` wires `.ndo_open`, `.ndo_stop`, `.ndo_start_xmit`, `.ndo_set_rx_mode`, VLAN add/remove, MTU change, stats, BPF/XDP, and timeout handling.
- Runtime structures come from `ixgbevf.h`: `struct ixgbevf_adapter`, `struct ixgbevf_ring`, `struct ixgbevf_q_vector`, Tx/Rx buffer records, state bits such as `__IXGBEVF_DOWN`, `__IXGBEVF_RESETTING`, `__IXGBEVF_SERVICE_SCHED`, and queue reset flags.
- Queue and interrupt APIs include `ixgbevf_init_interrupt_scheme()`, `ixgbevf_alloc_q_vectors()`, `ixgbevf_request_irq()`, `ixgbevf_configure_msix()`, `ixgbevf_poll()`, and queue-specific configure/clean functions.
- Data-path APIs include `ixgbevf_xmit_frame()`, `ixgbevf_xmit_frame_ring()`, `ixgbevf_clean_tx_irq()`, `ixgbevf_clean_rx_irq()`, XDP helpers such as `ixgbevf_xdp_setup()` and `ixgbevf_run_xdp()`, and descriptor programming helpers.

## Control Flow
Probe enables PCI, sets DMA masks, maps BAR0, allocates `net_device`, copies MAC/mailbox operation tables from `ixgbevf_info_tbl`, initializes software state, sets feature flags, initializes interrupts/q_vectors, registers the netdev, and initializes IPsec/stat state. Open allocates Tx/Rx descriptors, configures PF-negotiated RX modes/VLAN/IPsec, programs Tx/Rx rings, requests IRQs, sets real queue counts, enables NAPI/interrupts, and starts queues. NAPI first reclaims Tx completions, then divides Rx budget across rings, processes descriptors into XDP buffers or SKBs, and rearms interrupts when complete. Reset and watchdog work run through a singlethread workqueue: service timer schedules reset, queue reset, link update, stats update, and Tx hang checks. Close/down stops queues, disables Rx/Tx hardware, tears down NAPI/IRQs/timers, resets when possible, and frees DMA buffers.

## Dependencies
- Internal ixgbevf headers and hardware ops: `ixgbevf.h`, `vf.h`, `regs.h`, mailbox/MAC ops, IPsec and ethtool hooks referenced through included headers.
- Linux subsystems: PCI, netdevice, NAPI, MSI-X, DMA mapping, page allocation, SKB/GSO/checksum helpers, VLAN, XDP/BPF, timers/workqueues, PCI PM and AER/ERS.
- Hardware register access is abstracted through `IXGBE_READ_REG`, `IXGBE_WRITE_REG`, and register macros from `regs.h`.

## Integration Points
- The file is the central integration point between the kernel PCI bus and the Ethernet stack for `ixgbevf`.
- It calls `vf.c` MAC ops under `adapter->mbx_lock` for PF-mediated configuration such as MAC address, VLANs, receive mode, queue configuration, API negotiation, and link state.
- `mbx.c` provides the mailbox transport used by those MAC ops; `ixgbevf_main.c` selects legacy or newer mailbox ops after feature/API negotiation.
- XDP integrates through `ndo_bpf`, per-ring `xdp_prog`, XDP Tx rings, and `netdev->xdp_features`.
- Power management and PCI error recovery integrate via `DEFINE_SIMPLE_DEV_PM_OPS`, `ixgbevf_err_handler`, and `pci_driver` callbacks.

## Risks
- Mailbox/API negotiation failures can leave the adapter with conservative queue counts, disabled mailbox timeout, or PF-dependent startup failures.
- Tx/Rx ring reconfiguration is sensitive to queue state, DMA mappings, memory barriers, and descriptor ownership; missed ordering can corrupt buffers or hang queues.
- XDP mode changes require interrupt/queue reinitialization because buffer alignment and XDP rings cannot be switched dynamically.
- Reset paths are shared by watchdog, Tx timeout, PF reset, PM, and PCI error recovery; races are gated by state bits and RTNL but remain high-risk.
- Hardware removal reads return `IXGBE_FAILED_READ_REG`; callers must tolerate surprise removal and avoid touching unmapped BARs.

## Test/Build Signals
- Built as part of the `ixgbevf` kernel module and depends on normal kernel config for PCI, netdev, MSI-X, XDP/BPF, and optional IPsec.
- Compile signals include successful resolution of netdev ops, PCI driver callbacks, exported helper prototypes, and register/descriptor macros.
- Runtime signals include module load/probe logs, `register_netdev()` success, interface open/close, NAPI traffic, XDP attach/detach, VLAN/MAC changes, watchdog link messages, Tx timeout reset, suspend/resume, and PCI error recovery callbacks.
