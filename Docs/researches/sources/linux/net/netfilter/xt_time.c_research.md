# Research: sources/linux/net/netfilter/xt_time.c

## Purpose
`xt_time.c` implements the `time` match, allowing rules to match wall-clock date ranges, weekdays, month days, and time-of-day ranges.

## Important APIs/data structures
The module consumes `struct xt_time_info`. Internal `struct xtm` stores derived calendar fields. Helpers `localtime_1()`, `localtime_2()`, and `localtime_3()` progressively convert seconds to time/date fields. `xt_time_mt_reg` registers the match.

## Control flow
Packet matching reads current real time with `ktime_get_real_seconds()`, optionally adjusts for `sys_tz`, checks absolute date range, evaluates time-of-day including overnight and contiguous behavior, computes weekday, and computes monthday only when needed. Checkentry validates daytime bounds, flags, and contiguous constraints.

## Dependencies
Dependencies include x_tables, kernel time APIs, timezone state, leap-year helpers, and xt_time UAPI definitions.

## Integration points
Aliases `ipt_time` and `ip6t_time` expose the match. It integrates firewall policy with wall-clock scheduling.

## Risks
The match uses processing time rather than packet receive timestamp. Kernel timezone state can surprise users. Calendar conversion relies on static year-range tables and exact UAPI limits.

## Test/build signals
Build requires xtables and timekeeping APIs. Tests should cover date start/stop, weekdays, monthdays, daytime ranges, overnight ranges, contiguous behavior, local timezone flag, invalid flags/times, and midnight/leap-day boundaries.
