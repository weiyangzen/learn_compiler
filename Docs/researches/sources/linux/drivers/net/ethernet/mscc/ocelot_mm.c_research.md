# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_mm.c

## Purpose

This file implements MAC Merge Layer and Frame Preemption support for TSN-capable Ocelot-family switches. It exposes ethtool MM configuration/state behavior and manages the active preemptible traffic classes programmed into QSYS.

## Important APIs/Data Structures

- `struct ocelot_mm_state` entries in `ocelot->mm` hold per-port configured and active preemptible TCs, TX enable/active state, and verification status.
- `ocelot_port_set_mm()` and `ocelot_port_get_mm()` implement the ethtool MM set/get hooks used by higher-level driver code.
- `ocelot_port_change_fp()` updates frame-preemption TC masks, while `ocelot_port_update_active_preemptible_tcs()` commits the effective mask to hardware.
- `ocelot_mm_irq()` processes MAC Merge status interrupts for all ports.

## Control Flow

`ocelot_mm_init()` allocates per-port MM state if MM is supported and snapshots initial verification status from `DEV_MM_STATUS`. Set operations validate the configured minimum fragment size, update RX/TX MM enable bits, verification disable/time fields, and QSYS fragment-size fields under `fwd_domain_lock`. If TX is being disabled, the code explicitly processes and acknowledges the status transition to avoid an interrupt storm.

IRQ handling locks the forwarding-domain mutex, iterates ports, reads MM status for TX-enabled ports, updates verification state, tracks active/inactive TX preemption transitions, reprograms active preemptible TCs, logs unexpected P-frame sticky conditions, and acknowledges sticky bits. Active preemptible TCs are only programmed when TX preemption is active and, for QSGMII, when the port is at gigabit speed.

## Dependencies

The file depends on Linux ethtool MM APIs, Ocelot DEV and QSYS register definitions, port state such as PHY mode and speed, `ocelot->ops->tas_guard_bands_update()`, and `ocelot->fwd_domain_lock`.

## Integration Points

The netdev/ethtool layer calls set/get MM through Ocelot core hooks outside this subset. TAS guard-band recalculation and cut-through behavior are coordinated through `tas_guard_bands_update()`. Stats for MM counters are exposed by `ocelot_stats.c` when `mm_supported` is true.

## Risks

Correct locking is important because MM changes affect forwarding-domain behavior, guard bands, oversized-frame logic, and cut-through switching. QSGMII speed restrictions are platform-specific and easy to regress. Interrupt handling skips ports with TX disabled, which requires the explicit ACK path during disable to remain correct.

## Test/Build Signals

Build signals require ethtool MM structures and Ocelot DEV/QSYS macros. Runtime signals include `ethtool --set-mm`/get state working, expected verification transitions, no MM IRQ storms during disable, correct preemptible TC masks after link speed changes, and MM stats appearing when supported.
