# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.c

## Purpose

This file implements CN10K outbound IPsec crypto offload for the NIC driver using CPT hardware. It initializes and tears down a CPT LF, programs outbound security associations, registers XFRM device operations, prepares CPT/NIX send descriptors, and transmits outbound ESP packets through inline CPT processing.

## Important APIs/Data Structures

- `cn10k_ipsec_init()` sets SA size, workqueue state, XFRM ops, and `NETIF_F_HW_ESP` feature bits.
- `cn10k_ipsec_ethtool_init()` enables or disables CPT resources for IPsec offload.
- `cn10k_ipsec_clean()` tears down CPT state when offload is enabled.
- `cn10k_ipsec_xfrmdev_ops` exposes `.xdo_dev_state_add` and `.xdo_dev_state_delete`.
- CPT setup helpers attach/detach CPT LFs, allocate/free CPT LF resources, allocate the instruction queue, program queue registers, and enable/disable the IQ.
- `cn10k_outb_prepare_sa()` and `cn10k_outb_write_sa()` build and write `struct cn10k_tx_sa_s` contexts.
- `otx2_sqe_add_sg_ipsec()` and `cn10k_ipsec_transmit()` integrate with the TX path.

## Control Flow

Driver initialization calls `cn10k_ipsec_init()` only on supported CN10KA-B0/CN10KB devices. Enabling offload through ethtool calls `cn10k_outb_cpt_init()`: attach CPT LF, allocate CPT LF, initialize instruction queue memory/registers, configure inline outbound IPsec, enable IQ, set the CPT doorbell address, and mark offload enabled.

When userspace adds an XFRM state, `cn10k_ipsec_add_state()` rejects inbound offload and validates outbound state constraints: ESP, AES-GCM-ICV16, crypto offload, IPv4/IPv6, tunnel or transport mode, no ESN, no encap, no compression/auth algorithm, valid key length, and `seqiv`. A qmem SA is allocated, prepared in hardware byte order, written through a CPT WRITE_SA instruction, and stored in `x->xso.offload_handle`.

TX flow builds matching CPT scatter/gather data beside the NIX SQE, fills a CPT outbound IPsec instruction with offsets, lengths, PF function, result pointer, gather pointer, SA pointer, and engine group, advances SQ head, and flushes the CPT instruction through LMTST.

## Dependencies

- Depends on `CONFIG_XFRM_OFFLOAD` build selection from the Makefile.
- Includes XFRM, crypto AEAD/GCM headers, `otx2_common.h`, `otx2_struct.h`, and `cn10k_ipsec.h`.
- Uses AF mailbox messages for resource attach/detach, CPT LF allocation/free, and inline IPsec configuration.
- Uses DMA coherent memory, qmem allocation, static branches, workqueues, rtnl locking, and netdev feature negotiation.

## Integration Points

- XFRM core calls the registered xfrmdev ops when states are added or deleted.
- The NIC TX path calls `otx2_sqe_add_sg_ipsec()` and `cn10k_ipsec_transmit()` for packets with security path state.
- ethtool feature toggling controls CPT resource activation through `cn10k_ipsec_ethtool_init()`.
- Static key `cn10k_ipsec_sa_enabled` lets hot paths avoid extra work when no outbound SA exists.

## Risks

- Inbound offload is explicitly unsupported; callers must handle `-EOPNOTSUPP`.
- CPT state is serialized through an atomic state machine with polling delays; misuse can return `-ENODEV` or stall cleanup.
- `cn10k_outb_cptlf_iq_disable()` uses timeout/poll loops and register bit interpretation; hardware quirks can leave queues uncleared.
- SA write uses DMA allocations with `GFP_ATOMIC` and synchronous CPT completion polling, so failures under pressure must unwind correctly.
- TX path drops the skb on validation failure and must keep SQ head, DMA mappings, CPT result slots, and netdev queue accounting consistent.
- Cleanup refuses to disable CPT while SAs are installed, so feature toggling can return `-EBUSY`.

## Test/Build Signals

- Build signal: compiled only when `CONFIG_XFRM_OFFLOAD` adds `cn10k_ipsec.o`; header stubs cover non-offload builds.
- Runtime signal: `NETIF_F_HW_ESP` appears on supported devices, ethtool enables offload, outbound AES-GCM ESP states install, and packets transmit through CPT.
- Failure signal: XFRM extack validation messages, CPT response timeouts, `compcode`/`uc_compcode` errors, or feature disable returning busy identify this subsystem.
