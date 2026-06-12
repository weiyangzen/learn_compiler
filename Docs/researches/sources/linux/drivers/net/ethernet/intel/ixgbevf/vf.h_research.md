# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/vf.h

## Purpose
`vf.h` defines ixgbevf shared hardware abstractions: MAC operation callbacks, mailbox operation callbacks, hardware identity/state, mailbox stats/state, VF hardware stats, board info, register access wrappers, and declarations for queue/RSS helper functions.

## Important APIs/Data Structures
- `struct ixgbe_mac_operations`: reset/start/stop, link, API negotiation, MAC/VLAN/multicast/filter, link-state, and max-frame callbacks.
- `enum ixgbe_mac_type`: supported VF MAC families including 82599, X540, X550, X550EM, e610, and VF variants.
- `struct ixgbe_mac_info`: operation table, current/permanent addresses, type, filter type, link state, and max queue/vector counts.
- `struct ixgbe_mbx_operations`, `struct ixgbe_mbx_stats`, `struct ixgbe_mbx_info`: mailbox method table, counters, timeout/delay, cached read-to-clear bits, and size.
- `struct ixgbe_hw`: backpointer, MMIO base, MAC/mailbox substructures, PCI IDs, adapter-stopped flag, and negotiated API version.
- Register wrappers: `ixgbe_write_reg()`, `ixgbevf_read_reg()`, `IXGBE_READ_REG`, `IXGBE_WRITE_REG`, and array helpers.

## Control Flow
Most functions here are inline wrappers. Writes read `hw->hw_addr` with `READ_ONCE`, skip if removed, and call `writel()`. Reads are declared and implemented in `ixgbevf_main.c`, where failed reads trigger removal checks. The operation tables declared by these structures drive the higher-level control flow in `ixgbevf_main.c` and `vf.c`.

## Dependencies
- Includes Linux PCI, delay, interrupt, Ethernet, and netdevice headers.
- Includes `defines.h`, `regs.h`, and `mbx.h`; the include relationship is guarded but tightly couples hardware constants, mailbox protocol, and hardware structs.

## Integration Points
- Used by all ixgbevf source files as the central type contract.
- `vf.c` fills `struct ixgbe_mac_operations`; `mbx.c` fills `struct ixgbe_mbx_operations`; `ixgbevf_main.c` owns `struct ixgbe_hw` inside adapter state and calls through both tables.
- Queue/RSS declarations expose `ixgbevf_get_queues()`, `ixgbevf_get_reta_locked()`, and `ixgbevf_get_rss_key_locked()` to other ixgbevf compilation units.

## Risks
- The header forms a circular-looking dependency with `mbx.h`; include guards and forward declarations prevent recursion, but changes need care.
- Register access must tolerate surprise removal; bypassing wrappers would miss `IXGBE_REMOVED` handling.
- Callback table changes require coordinated updates in both normal and Hyper-V MAC ops.
- `IXGBE_FAILED_READ_REG` is a valid all-ones sentinel, so callers must avoid treating it as normal hardware data.

## Test/Build Signals
- Build failures in this header usually appear widely because every ixgbevf file depends on it.
- Runtime signals include safe removed-device handling, correct callback dispatch, mailbox statistics, and stable PCI/MMIO identity state during probe/reset/remove.
