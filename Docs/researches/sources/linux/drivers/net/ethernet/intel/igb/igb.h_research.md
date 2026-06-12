# Research: sources/linux/drivers/net/ethernet/intel/igb/igb.h

## Purpose

`igb.h` is the main private header for the Linux igb driver. It defines adapter-wide constants, queue/ring data structures, VF and MAC filter state, hwmon buffers, network flow classification structures, PTP/XDP/AF_XDP integration state, driver flags, exported internal function prototypes, and small inline helpers used across igb source files.

## Important APIs/Data Structures

- Core adapter object: `struct igb_adapter` aggregates `net_device`, PCI device, `struct e1000_hw`, statistics, TX/RX rings, q_vectors, timers/work items, PTP state, RSS state, NFC filters, VF resources, hwmon state, and XDP/AF_XDP state.
- Ring path structures: `struct igb_ring`, `struct igb_tx_buffer`, `struct igb_rx_buffer`, `struct igb_q_vector`, `struct igb_ring_container`, and queue stats structures.
- Virtualization and filtering: `struct vf_data_storage`, `struct vf_mac_filter`, `struct igb_nfc_input`, `struct igb_nfc_filter`, `struct igb_mac_addr`, and related flags.
- HWMON structures under `CONFIG_IGB_HWMON`: `struct hwmon_attr` and `struct hwmon_buff`.
- Inline helpers include RX buffer sizing/page-order helpers, descriptor address helpers, descriptor status testing, unused descriptor calculation, PHY op wrappers, XDP tail update, XDP queue mapping, and XDP enabled checks.
- Declares major internal entry points implemented elsewhere: open/close/up/down/reset, resource setup/free, queue reinit, ethtool ops install, PTP, RX/TX paths, RSS table writes, NFC filter add/erase, MAC steering filters, and XSK support.

## Control Flow

- Most of the file is declarative. Inline helpers encode key decisions:
  - RX buffer size chooses 3K, build_skb, or 2K style buffers depending on ring flags and page size.
  - `igb_desc_unused` computes ring free descriptors from `next_to_clean` and `next_to_use`.
  - PHY wrappers call the corresponding `hw->phy.ops` callback only if installed.
  - XDP tail update asserts the TX queue lock, uses a write memory barrier, then updates the MMIO tail.
  - XDP TX queue mapping selects a TX ring from the current CPU modulo the adapter's TX queue count.

## Dependencies

- Includes igb hardware headers `e1000_mac.h` and `e1000_82575.h`.
- Pulls in Linux networking, PCI, I2C, MDIO, PTP, lockdep, VLAN, XDP, and AF_XDP headers.
- Many macros depend on local variables named `hw` or `adapter`, notably descriptor threshold macros.

## Integration Points

- This header is included by `igb_ethtool.c`, `igb_hwmon.c`, and the rest of the igb driver to share the private adapter contract.
- `igb_ethtool.c` uses adapter fields, ring constants, NFC structures, RSS table size, and exported filter/RSS helpers.
- `igb_hwmon.c` uses the `CONFIG_IGB_HWMON` structures and `igb_sysfs_init/exit` declarations.
- XDP/AF_XDP paths use the ring structures and helper prototypes to share queues with normal networking.

## Risks

- The visible source contains duplicate enum/member lines such as repeated `IGB_TYPE_XDP` and repeated `rss_queues`; these are direct compile risks if present in the actual build input.
- Many constants encode hardware limits. Raising queue, descriptor, VF, or RETA sizes without matching hardware support would corrupt programming paths.
- Inline helpers rely on lock and memory-order assumptions; for example, `igb_xdp_ring_update_tail` requires the netdev TX queue lock.
- `struct igb_adapter` is a large shared mutable object. Changes can affect ethtool, NAPI, reset, PTP, VF, XDP, and hwmon paths simultaneously.

## Test/Build Signals

- A clean driver build is the primary signal because this header fans out to nearly every igb compilation unit.
- Runtime signals include successful probe/open, TX/RX traffic, queue reconfiguration, ethtool stats, PTP timestamping, hwmon registration when enabled, RSS/NFC updates, and XDP/AF_XDP attach/detach.
- Static analysis should watch for structure field duplication, lockless adapter state access, and macro assumptions about local variable names.
