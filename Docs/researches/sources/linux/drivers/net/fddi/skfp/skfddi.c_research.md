# Research: sources/linux/drivers/net/fddi/skfp/skfddi.c

## Purpose

This file is the Linux PCI/netdevice glue for the SysKonnect SK-55xx/SK-58xx FDDI adapter family. It binds the PCI device, allocates the FDDI `net_device`, initializes the SysKonnect hardware module, translates Linux transmit and receive buffers to hardware descriptors, and exposes callbacks expected by the shared SMT/HWM code.

## Important APIs/Data Structures

- `skfp_netdev_ops` wires the driver into networking through `skfp_open`, `skfp_close`, `skfp_send_pkt`, stats, multicast, MAC address, and private ioctl callbacks.
- `skfp_init_one` and `skfp_remove_one` implement PCI probe/remove around `alloc_fddidev`, BAR mapping, DMA mask/resource ownership, `register_netdev`, and cleanup.
- `struct s_smc` is the board-wide shared context; its `os` substructure (`skfddi_priv`) carries Linux objects such as `pdev`, locks, DMA memory, queues, and statistics.
- Hardware-module callbacks include `mac_drv_get_space`, `mac_drv_get_desc_mem`, `dma_complete`, `mac_drv_tx_complete`, `mac_drv_rx_complete`, `mac_drv_requeue_rxd`, `mac_drv_fill_rxd`, and `mac_drv_rx_init`.
- `ResetAdapter`, `send_queued_packets`, `CheckSourceAddress`, and the ring/state indication functions adapt Linux policy to the FDDI SMT state machines.

## Control Flow

- Probe enables PCI, claims regions, maps MMIO or PIO registers, allocates an FDDI netdev, stores PCI and base address state in `struct s_smc`, calls `skfp_driver_init`, then registers the netdev.
- Driver initialization allocates coherent local/shared buffers, resets the card, initializes the hardware module, reads the canonical FDDI address, and calls `smt_reset_defaults`.
- Opening the interface requests a shared IRQ, restores the factory address, runs `init_smt`, brings SMT online, clears multicast state, disables promiscuous mode, and starts the transmit queue.
- Interrupt handling filters shared IRQs by hardware mask/status, disables adapter IRQs, takes `DriverLock`, calls `fddi_isr`, services deferred reset requests, releases the lock, and reenables adapter IRQs.
- Transmit queues skbs into hardware descriptors via `hwm_tx_init` and `hwm_tx_frag`; completion unmaps DMA and frees the skb.
- Receive completion validates a single-fragment frame, removes any FDDI routing information field, updates counters, converts the frame for the Linux FDDI stack, and requeues or refills RX descriptors.

## Dependencies

- Linux PCI, netdevice, FDDI, skb, DMA mapping, IRQ, spinlock, and userspace-copy APIs.
- SysKonnect headers under `h/`, especially `types.h`, `skfbi.h`, `fddi.h`, `smc.h`, and `smtstate.h`.
- Hardware-module functions such as `mac_drv_init`, `fddi_isr`, `hwm_tx_init`, `hwm_tx_frag`, `hwm_rx_frag`, `mac_drv_rx_mode`, and queue helpers.
- SMT/CMT entry points from the sibling files, including `smt_reset_defaults`, `init_smt`, `smt_online`, and state-change callbacks.

## Integration Points

- Linux networking integrates through `register_netdev`, `netif_start_queue`, `netif_rx`, `fddi_type_trans`, multicast programming, and address changes.
- PCI integration is via the `skfddi_pci_driver` registered by `module_pci_driver`.
- The SysKonnect hardware module calls back into this file for memory allocation, descriptor memory, DMA completion, RX/TX completion, and reset indication.
- SMT state machines use `smt_get_time`, `ring_status_indication`, `smt_stat_counter`, and state-change hooks supplied here.
- Private ioctls bridge selected userspace commands to FDDI/SMT management behavior.

## Risks

- DMA ownership is split between `dma_complete`, TX/RX completion, and descriptor requeueing; missing an unmap or reusing an skb too early can corrupt memory.
- The driver assumes one RX fragment for normal receive paths; multi-fragment cases are treated as errors and requeued.
- IRQ handling depends on disabling adapter IRQs and holding `DriverLock` around the hardware ISR; reordering this path could race resets or descriptor completion.
- FDDI source-address and routing-information adjustments manipulate bytes in-place, so malformed short frames or wrong offsets would affect packet delivery.
- Probe and open have many partial-initialization cleanup paths; failure handling must preserve coherent memory, BAR mappings, IRQ state, and netdev registration order.

## Test/Build Signals

- Build signal: `skfddi.c` compiles into the `skfddi` PCI driver with the older FDDI headers and hardware-module callbacks resolved.
- Probe signal: boot logs show the SysKonnect driver banner and a registered `fddi*` device for `PCI_VENDOR_ID_SK` / `PCI_DEVICE_ID_SK_FP`.
- Runtime signal: `ip link set fddiX up/down`, IRQ delivery, transmit completion, receive packet delivery, multicast programming, and MAC address changes exercise the main paths.
- Failure signal: DMA mapping warnings, stuck queues, repeated reset indications, `Multi-fragment receive` messages, or inability to remap/claim PCI regions point at this file's integration boundaries.
