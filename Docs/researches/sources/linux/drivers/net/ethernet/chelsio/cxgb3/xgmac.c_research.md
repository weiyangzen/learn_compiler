# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/xgmac.c

## Purpose

This file implements cxgb3 XGMAC control for Chelsio T3 adapters. It handles MAC and SERDES resets, exact and hash address filters, MTU and flow-control programming, TX/RX enable/disable, a T3 B2 watchdog/reset workaround, and periodic RMON statistics accumulation.

## Important APIs/data structures

- `t3_mac_reset()` resets MAC datapath registers, RX/TX FIFOs, PCS/RGMII/XG2G blocks, SERDES, frame sizing, and clears `struct cmac` stats.
- `t3b2_mac_reset()` is a T3 B2-specific recovery path which disables port activity, drains FIFOs, adjusts TP drop configuration, resets the MAC, and restores traffic.
- `t3_mac_set_address()`, `t3_mac_set_num_ucast()`, and `t3_mac_set_rx_mode()` maintain exact unicast filters and multicast hash filters.
- `t3_mac_set_mtu()` adjusts max frame size, drains RX FIFO when live on newer revisions, and recalculates pause watermarks and TX FIFO thresholds.
- `t3_mac_set_speed_duplex_fc()` sets port speed and pause behavior.
- `t3_mac_enable()`, `t3_mac_disable()`, `t3b2_mac_watchdog_task()`, and `t3_mac_update_stats()` are the runtime control and monitoring entry points.

## Control flow

Reset starts by asserting MAC reset, writing default RX/TX/stat/register values, setting FIFO behavior, and applying XAUI reset handling when needed. For revision 0 XAUI it waits for CMU lock; newer revisions use `xaui_serdes_reset()`. The reset then programs max receive frame size and selects PCS/RGMII/XG2G reset bits according to port mode.

RX mode updates first set or clear promiscuous copy-all. Multicast addresses are installed into unused exact filters until `EXACT_ADDR_FILTERS` is exhausted; remaining addresses contribute to the low/high multicast hash registers. MTU changes validate maximum size, update hardware max packet fields, drain RX FIFO safely if RX is enabled on B2 or later, and recompute RX pause low/high watermarks, TX thresholds, interpacket gap, pause timer, and pause quanta.

The watchdog compares TX frame progress, TP drop count, SPI4 SOP count, and RX pause count. It toggles TX enable for transient stuck cases and escalates to `t3b2_mac_reset()` after repeated toggles. Stats update reads clear-on-read RMON counters into `mac->stats`, with special handling for `rx_cong_drops`.

## Dependencies

The implementation depends on `common.h` and `regs.h` for `struct cmac`, `struct adapter`, register addresses, bitfield helpers, chip revision helpers, port-mode helpers, and register I/O wrappers like `t3_read_reg()`, `t3_write_reg()`, `t3_set_reg_field()`, `t3_wait_op_done()`, and `t3_write_regs()`. It also depends on Linux netdevice flags and multicast address iteration.

## Integration points

These functions are called by cxgb3 adapter initialization, link management, netdevice RX mode updates, MTU changes, flow-control configuration, watchdog work, and statistics export. The exact-filter helpers are coupled to the port's unicast/multicast programming policy.

## Risks

- Register sequencing is timing-sensitive; missing flush reads or delays can leave reset or SERDES state unstable.
- `t3_mac_set_mtu()` temporarily disables normal RX filtering while draining FIFO; failure paths must restore RX config and exact filters.
- The watchdog only infers lack of forward progress from counters, so false positives could reset a live MAC under unusual counter behavior.
- Address filter allocation is limited to eight exact filters and falls back to hash matching, which can admit multicast hash collisions.

## Test/build signals

Build coverage comes from the cxgb3 driver. Runtime signals include successful port reset on 1G/10G/XAUI modes, multicast/promiscuous mode changes, MTU changes under traffic, watchdog recovery on B2 hardware, stable pause behavior, and monotonically sensible ethtool statistics.
