# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/ixgbevf.h

## Purpose
This is the central private header for the `ixgbevf` driver. It defines Tx/Rx ring buffers, queue vectors, adapter state, driver limits, descriptor helpers, buffer-size policy, feature flags, board IDs, lifecycle prototypes, ethtool/IPsec hooks, and mailbox helper declarations.

## Important APIs/Data Structures
- `struct ixgbevf_tx_buffer` tracks per-descriptor skb/XDP data, DMA mapping, byte/segment counts, protocol, timestamp, next descriptor to watch, and Tx flags.
- `struct ixgbevf_rx_buffer` tracks per-Rx descriptor DMA/page state and page reuse bias.
- `struct ixgbevf_ring` is the core Tx/Rx/XDP queue object: descriptors, DMA address, producer/consumer indexes, buffer arrays, state bits, stats, XDP RX queue info, hardware tail pointer, register index, and queue index.
- `struct ixgbevf_ring_container` groups rings per interrupt vector and stores aggregate byte/packet counts plus ITR state.
- `struct ixgbevf_q_vector` combines NAPI state, vector index, Rx/Tx ring containers, adapter backpointer, and dynamically allocated rings.
- `struct ixgbevf_adapter` owns queues, vectors, netdev/PCI/hardware pointers, XDP program, mailbox lock, RSS state, flags, feature support, timers/work, link state, statistics, and optional IPsec state.
- Inline helpers include `ixgbevf_rx_bufsz()`, `ixgbevf_rx_pg_order()`, `ixgbevf_test_staterr()`, `ixgbevf_desc_unused()`, and `ixgbevf_write_tail()`.
- Descriptor access macros `IXGBEVF_RX_DESC`, `IXGBEVF_TX_DESC`, and `IXGBEVF_TX_CTXTDESC` map ring descriptor memory to typed entries.

## Control Flow
The header itself has only inline helper flow. Buffer-size helpers choose 3K, build_skb-sized, or 2K Rx buffers based on ring state and page size. Descriptor-unused logic computes free ring slots from `next_to_clean` and `next_to_use`. IPsec declarations compile either real functions or no-op stubs depending on `CONFIG_IXGBEVF_IPSEC`, allowing common call sites to remain simple.

## Dependencies
- Includes Linux types, bit operations, timers, I/O, netdevice, VLAN, u64 stats sync, and XDP headers.
- Includes `vf.h` for VF hardware structures/operations and `ipsec.h` for IPsec data types.
- Uses constants and descriptor layouts from the VF hardware definition layer.

## Integration Points
- All main driver C files share this header for adapter/ring layout and common prototypes.
- `ethtool.c` reads adapter/ring fields and calls lifecycle/resource helpers declared here.
- `ipsec.c` attaches to `adapter->ipsec` and uses the Tx/Rx ring and Tx buffer types declared here.
- XDP and main data-path code use ring state bits, descriptor macros, XDP queue fields, and Tx flags.
- Mailbox operations use `ixgbevf_poll_mbx()` and `ixgbevf_write_mbx()` declarations.

## Risks
- Structure layout is shared across the driver; changes to ring or adapter fields have broad data-path, stats, ethtool, XDP, and IPsec impact.
- Ring index helpers assume normal circular-ring invariants. Incorrect `next_to_use`/`next_to_clean` updates elsewhere can produce descriptor leaks or overwrite in-use descriptors.
- Conditional IPsec stubs return success/no-op-like values for disabled builds. Call sites must not depend on side effects when IPsec is unavailable.
- Queue limits are fixed to VF maximums; code adding queues must respect array sizes for Tx, Rx, XDP, and MSI-X vectors.
- Many state flags are bit indexes into `unsigned long` fields. Reordering or reuse can break synchronization with lifecycle code.

## Test/Build Signals
- Full `ixgbevf` builds exercise this header through every translation unit.
- Useful build matrix includes IPsec enabled/disabled, XDP enabled paths, and architectures with different page sizes or word sizes to cover conditional buffer fields and Rx buffer sizing.
- Runtime signals include clean probe/remove, open/close/reset, Tx/Rx traffic, XDP program attach/detach, ethtool stats/ring changes, RSS configuration, mailbox operations, and IPsec offload where enabled.
