# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0.c

## Purpose
`hw_atl_a0.c` implements the `aq_hw_ops` backend for first-generation Atlantic A0 hardware. It defines per-board capabilities, resets and initializes hardware blocks, programs TX/RX paths, RSS, QoS, offloads, descriptors, interrupts, packet filters, multicast filters, interrupt moderation, and L3/L4 filters.

## Important APIs/Data Structures
- `hw_atl_a0_caps_aqc100/107/108/109` describe media type, speed masks, descriptor limits, feature flags, vector count, MTU, and register count.
- `hw_atl_a0_hw_reset()`, `hw_atl_a0_hw_init()`, `hw_atl_a0_hw_start()`, and `hw_atl_a0_hw_stop()` implement lifecycle hooks.
- Ring hooks include TX/RX init/start/stop, TX descriptor emission, TX head update, RX descriptor fill, and RX writeback parsing.
- Filter hooks include packet filter, multicast list, and L3/L4 filter set/clear.
- `const struct aq_hw_ops hw_atl_ops_a0` exports the operation table consumed by PCI probe.

## Control Flow
Reset toggles global/PCI/RX/TX reset controls, polls for reset completion, resets IRQs, asks firmware to enter `MPI_RESET`, and checks hardware error flags. Initialization sets TX and RX paths, programs MAC address, asks firmware for link speed and `MPI_INIT`, applies QoS/RSS/hash settings, resets link status, updates stats, configures interrupt global control/masks/maps, and enables offloads.

TX xmit walks prepared `aq_ring_buff_s` entries, emits context descriptors for GSO, emits data descriptors with DMA address/length/checksum/LSO/EOP/writeback bits, advances the software tail, and writes the hardware tail pointer. RX receive scans hardware writebacks until not done, handles A0-specific descriptor reset workaround, decodes checksum/RSS/error/jumbo/EOP state into `aq_ring_buff_s`, and advances `hw_head`.

## Dependencies
It depends on `aq_hw.h`, `aq_hw_utils.h`, `aq_ring.h`, `aq_nic.h`, A0 internal constants, and low-level Atlantic register accessors in `hw_atl_llh.h` plus firmware helpers in `hw_atl_utils.h`.

## Integration Points
`aq_pci_func.c` selects `hw_atl_ops_a0` for specific device IDs/revisions. `aq_nic.c` calls lifecycle/offload/filter/IRQ ops. `aq_vec.c` and `aq_ring.c` call ring operations from NAPI and TX paths. Firmware ops are initialized by `hw_atl_utils_initfw` through `.hw_prepare`.

## Risks
- A0 supports only one traffic class but still participates in generic TC/RSS mapping; mismatched config would be invalid.
- Descriptor bit programming is tightly coupled to `aq_ring_buff_s` flags and A0 descriptor layout.
- RX writeback parsing includes hardware workaround paths for descriptor status anomalies.
- The listed source contains an apparent duplicate `return err;` in `hw_atl_a0_hw_ring_tx_head_update()`, a small quality/build-warning signal.

## Test/Build Signals
Build signals include all low-level A0 register accessors and descriptor structures resolving. Runtime signals include successful reset/init, link speed programming, RSS table writes without polling timeout, TX/RX traffic with checksum/GSO, multicast/promisc filter behavior, L3/L4 filter programming, IRQ moderation changes, and no RX descriptor reset loops under load.
