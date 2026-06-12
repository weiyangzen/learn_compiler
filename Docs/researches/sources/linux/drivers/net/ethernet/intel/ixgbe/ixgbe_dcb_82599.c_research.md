# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.c

## Purpose

`ixgbe_dcb_82599.c` programs Data Center Bridging hardware for 82599-style MACs, including 82599EB, X540, X550, X550EM_x, and x550em_a as selected by the generic DCB dispatcher. It configures Rx packet arbitration, Tx descriptor arbitration, Tx packet arbitration, priority flow control, and traffic-class statistics for this register model.

## Important APIs and Data Structures

Exported APIs are `ixgbe_dcb_config_rx_arbiter_82599`, `ixgbe_dcb_config_tx_desc_arbiter_82599`, `ixgbe_dcb_config_tx_data_arbiter_82599`, `ixgbe_dcb_config_pfc_82599`, and `ixgbe_dcb_hw_config_82599`. Inputs are per-TC credit arrays (`refill`, `max`), per-TC BWG and priority arrays (`bwg_id`, `prio_type`), a PFC priority bitmask, and a user-priority-to-TC mapping array `prio_tc`.

`struct ixgbe_hw` supplies MAC type, register access, and flow-control watermarks. The implementation uses shared DCB enum values such as `prio_group` and `prio_link`.

## Control Flow

`ixgbe_dcb_hw_config_82599` applies the complete sequence: Rx arbiter, Tx descriptor arbiter, Tx data arbiter, PFC, then TC statistics.

The Rx arbiter first disables arbitration while setting recycle and arbitration mode bits in `RTRPCS`. It writes the priority-to-TC map into `RTRUP2TC`, programs each TC's refill/max/BWG/link-strict values into `RTRPT4C(i)`, then re-enables the Rx packet arbiter.

The Tx descriptor arbiter clears all 128 per-Tx-queue credits by selecting each queue through `RTTDQSEL` and writing `RTTDT1C` to zero. It then writes per-TC descriptor arbitration credits and priority flags to `RTTDT2C(i)` and enables descriptor-plane WSP/recycle behavior through `RTTDCS`.

The Tx data arbiter disables `RTTPCS`, writes the transmit UP-to-TC map to `RTTUP2TC`, programs per-TC packet-plane credits and priority flags into `RTTPT2C(i)`, and re-enables the packet arbiter with the DCB arbitration delay.

The PFC path enables transmit priority flow control in `FCCFG`, configures receive PFC in `MFLCN`, uses per-TC receive PFC masks on X540 and newer devices, determines the maximum active TC from `prio_tc`, programs thresholds for enabled TCs, applies a fallback high-water mark for disabled TCs to avoid Tx-switch hangs, clears unused TC threshold registers, and programs pause timers.

## Dependencies

The file includes `ixgbe.h`, `ixgbe_type.h`, `ixgbe_dcb.h`, and `ixgbe_dcb_82599.h`. It depends on 82599-specific register bit definitions from the header and shared `IXGBE_READ_REG`/`IXGBE_WRITE_REG` macros.

## Integration Points

Generic DCB code calls these functions for 82599-family MACs. DCB netlink changes flow through `ixgbe_dcb.c` into this file after userspace changes ETS/PFC settings. Flow-control watermarks in `hw->fc` are shared with non-DCB flow-control paths. Statistics mapping affects how later driver stats represent TC-level traffic.

## Risks

The implementation assumes `prio_tc` values are valid TC numbers. Invalid mappings can produce incorrect `RTRUP2TC`/`RTTUP2TC` contents or make PFC threshold programming address the wrong TC. PFC behavior differs for X540 and newer MACs because they support per-TC Rx PFC masking; regressions here can affect only some hardware generations. Clearing 128 per-queue descriptor credits is broad and must happen before TC arbitration is relied upon. Threshold fallback for disabled PFC TCs is required to avoid hangs when the internal Tx switch is enabled.

## Test and Build Signals

Build signals include compiling this object with DCB enabled and linking it with generic DCB support. Runtime signals include correct IEEE/CEE DCB setup on 82599-family devices, accurate UP-to-TC mapping for both Rx and Tx, PFC pause behavior matching priority masks, absence of Tx hangs under heavy Rx load, and statistics counters grouped according to the TC allocation pattern.
