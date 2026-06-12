# Research: sources/linux/include/net/pie.h

## Purpose
Defines Proportional Integral controller Enhanced qdisc parameters, runtime variables, stats, SKB control block accessors, and AQM helper declarations.

## Important APIs/Data Structures
`struct pie_params`, `struct pie_vars`, `struct pie_stats`, `struct pie_skb_cb`, initialization helpers, enqueue-time helpers, `pie_drop_early`, dequeue processing, and probability calculation.

Source inventory: 4 structs, 0 enums, 0 callback typedefs, 5 macros, and 8 function declarations or inline helpers. Representative structs: `pie_params`, `pie_vars`, `pie_stats`, `pie_skb_cb`. Representative enums: none found in this header. Representative macros: `MAX_PROB`, `DTIME_INVALID`, `QUEUE_THRESHOLD`, `DQCOUNT_INVALID`, `PIE_SCALE`. Representative functions/helpers: `pie_params_init`, `pie_vars_init`, `get_pie_cb`, `pie_get_enqueue_time`, `pie_set_enqueue_time`, `pie_drop_early`, `pie_process_dequeue`, `pie_calculate_probability`.

## Control Flow
PIE qdiscs initialize tuning parameters and vars, stamp enqueue time into SKB control blocks, update dequeue delay statistics, periodically calculate drop probability, and call early drop/mark decisions.

## Dependencies
The header includes `<linux/ktime.h>`, `<linux/skbuff.h>`, `<linux/types.h>`, `<net/inet_ecn.h>`, `<net/pkt_sched.h>`. Its include guard is `__NET_SCHED_PIE_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by PIE-based traffic-control qdiscs and the packet scheduler time type from `pkt_sched.h`.

## Risks
Fixed-point probability scaling, invalid timestamp sentinels, and SKB control block layout are easy to corrupt. Parameters must match tc netlink units expected by qdisc implementations.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/pie.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
