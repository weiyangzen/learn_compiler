# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_rew.h

## Purpose

This header defines Ocelot REW, or rewriter, register group sizes and bitfields. The rewriter controls egress VLAN tagging, tag selection, PCP/DEI mapping, PTP rewrite behavior, redundancy tags, DSCP remapping, and sticky rewrite errors.

## Important APIs/Data Structures

- `REW_PORT_VLAN_CFG_*` defines per-port default VLAN TPID, PCP, DEI, and VID fields.
- `REW_TAG_CFG_*` defines tag configuration, TPID selection, VID selection, PCP selection, and DEI selection.
- `REW_PORT_CFG_*` controls ES0 enable, FCS update behavior, CPU FCS update, flush, and age-disable bits.
- `REW_PTP_CFG_*` defines per-port PTP rewrite controls, including one-step/two-step disable and UDP keep behavior.
- Group-size and row-size macros document hardware register layout for per-port and table-like REW blocks.

## Control Flow

The header has no runtime control flow. It provides bitfield encoders, masks, and decoders that implementation files use when programming rewriter registers.

## Dependencies

Consumers rely on Linux `BIT()` and `GENMASK()` macros. The header is part of the Ocelot register map contract and must stay synchronized with chip register definitions and the logical register IDs in the Ocelot map.

## Integration Points

In this subset, ES0 VLAN push/modify decisions are parsed in `ocelot_flower.c`, while actual rewriter register programming is handled by VCAP/core code outside the listed files. PTP rewrite policy is selected in `ocelot_ptp.c` through IFH rewrite operations and interacts conceptually with the REW PTP configuration fields.

## Risks

This header is pure bitfield data, so errors manifest as incorrect VLAN tags, FCS behavior, PTP correction, or rewrite failures. The sticky bit `REW_REW_STICKY_ES0_TAGB_PUSH_FAILED` is defined but handling is not visible in the subset, so observability depends on other modules.

## Test/Build Signals

Build signals are successful compilation of Ocelot rewriter and VCAP users. Runtime signals include correct egress VLAN push/pop/modify behavior, expected PTP rewrite behavior, no ES0 tag push failures, and correct FCS update behavior for CPU and non-CPU traffic.
