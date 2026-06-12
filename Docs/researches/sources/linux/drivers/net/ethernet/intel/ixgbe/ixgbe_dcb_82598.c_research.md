# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.c

## Purpose

`ixgbe_dcb_82598.c` programs Data Center Bridging registers for the 82598EB hardware generation. It receives generic DCB arrays from `ixgbe_dcb.c` and applies them to the 82598 Rx arbiter, Tx descriptor arbiter, Tx data arbiter, PFC thresholds, pause timers, and queue-statistics mappings.

## Important APIs and Data Structures

The exported APIs are `ixgbe_dcb_config_rx_arbiter_82598`, `ixgbe_dcb_config_tx_desc_arbiter_82598`, `ixgbe_dcb_config_tx_data_arbiter_82598`, `ixgbe_dcb_config_pfc_82598`, and `ixgbe_dcb_hw_config_82598`. Inputs are flat arrays indexed by traffic class: `refill`, `max`, `bwg_id`, and `prio_type`, plus a PFC enable bitmask. The code uses `struct ixgbe_hw` for register access and flow-control thresholds (`hw->fc.low_water`, `hw->fc.high_water`, `hw->fc.pause_time`).

## Control Flow

`ixgbe_dcb_hw_config_82598` is the top-level sequence. It configures the Rx arbiter, Tx descriptor arbiter, Tx data arbiter, PFC, and TC statistics in that order.

The Rx arbiter path enables user-priority mapping in `RUPPBMR`, enables receive recycle and DFP arbitration in `RMCS`, writes each TC's refill/max/LSP state to `RT2CR(i)`, enables multiple packet buffers and multiple cores in `RDRXCTL`, and clears descriptor bypass in `RXCTRL`.

The Tx descriptor arbiter enables descriptor arbitration in `DPMCS`, enables the TSO expansion factor, sets max TSO size fields, and writes per-TC credits, BWG IDs, and group/link strict priority bits to `TDTQ2TCCR(i)`. The Tx data arbiter enables the data-plane arbiter in `PDPMCS`, writes per-TC credits and priority bits to `TDPT2TCCR(i)`, and enables Tx packet-buffer division in `DTXCTL`.

The PFC path enables transmit priority flow control in `RMCS`, enables or disables receive PFC in `FCTRL`, programs low/high watermarks only for enabled TCs, writes pause quanta to `FCTTV`, and writes refresh threshold to `FCRTV`. Statistics mapping assigns receive queues and transmit queues to TC-specific statistic counters.

## Dependencies

This file includes `ixgbe.h`, `ixgbe_type.h`, `ixgbe_dcb.h`, and `ixgbe_dcb_82598.h`. It relies on 82598 DCB register definitions and bit masks from the 82598 DCB header, plus common register access macros and shared DCB constants such as `MAX_TRAFFIC_CLASS`.

## Integration Points

The generic DCB dispatcher calls `ixgbe_dcb_hw_config_82598` for `ixgbe_mac_82598EB`. `ixgbe_dcb_hw_ets_config` can also call the individual arbiter functions for IEEE ETS-style reconfiguration. Flow-control setup supplies watermark and pause-time values in `hw->fc`. Queue statistics integration affects later stats collection by grouping queues into TC counters.

## Risks

This code assumes all input arrays have at least `MAX_TRAFFIC_CLASS` entries and contain already-validated credit and priority values. It performs no bounds checking on credits before shifting them into hardware fields. PFC watermark programming depends on valid `hw->fc` thresholds; bad thresholds can create pause-frame storms or ineffective PFC. Register ordering matters because arbiters are enabled while per-TC registers are being programmed in some paths.

## Test and Build Signals

Build signals require compiling the 82598 DCB object with DCB support. Runtime signals include successful DCB enablement on 82598EB hardware, correct traffic-class scheduling, correct PFC pause behavior per enabled TC, no TSO starvation under DCB, and statistics counters grouped according to the programmed TC layout.
