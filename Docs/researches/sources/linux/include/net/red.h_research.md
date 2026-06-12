# Research: sources/linux/include/net/red.h

## Purpose
Defines Random Early Detection parameters, variables, stats, fixed-point probability helpers, average queue calculations, and action selection logic.

## Important APIs/Data Structures
`struct red_parms`, `struct red_vars`, `struct red_stats`, `red_check_params`, `red_set_parms`, qavg calculators, `red_mark_probability`, `red_cmp_thresh`, `red_action`, and adaptive algorithm helper.

Source inventory: 7 structs, 2 enums, 0 callback typedefs, 6 macros, and 20 function declarations or inline helpers. Representative structs: `red_stats`, `red_parms`, `reciprocal_value`, `red_vars`, `nlattr`, `nla_bitfield32`, `netlink_ext_ack`. Representative enums: `(anonymous)`. Representative macros: `RED_ONE_PERCENT`, `MAX_P_MIN`, `MAX_P_MAX`, `MAX_P_ALPHA`, `RED_STAB_SIZE`, `RED_STAB_MASK`. Representative functions/helpers: `mark`, `red_maxp`, `red_set_vars`, `red_check_params`, `red_get_flags`, `red_validate_flags`, `red_set_parms`, `red_is_idling`, `red_start_of_idle_period`, `red_end_of_idle_period`, plus 10 more.

## Control Flow
RED qdiscs maintain an exponentially weighted queue average, model idle decay using a lookup table, compare thresholds, compute probabilistic marking/drop decisions, and optionally adapt max probability.

## Dependencies
The header includes `<linux/types.h>`, `<linux/bug.h>`, `<net/pkt_sched.h>`, `<net/inet_ecn.h>`, `<net/dsfield.h>`, `<linux/reciprocal_div.h>`. Its include guard is `__NET_SCHED_RED_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by RED/GRED traffic-control qdiscs and qdisc statistics/ECN marking paths.

## Risks
Fixed-point math, idle-time decay table indexing, flag validation, and ECN/harddrop decisions directly affect congestion behavior and packet loss.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/red.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
