# Research: sources/linux/tools/testing/selftests/net/forwarding/router_mpath_nh_lib.sh

## Purpose
This helper library provides reusable nexthop statistics and 16-bit nexthop group checks for the nexthop multipath router tests. It is not standalone; it is sourced by scripts that define topology variables and traffic generation context.

## Important APIs/Data Structures
Important functions are `nh_stats_do_test`, `nh_stats_test_dispatch_swhw`, `nh_stats_test_dispatch`, `__nh_stats_test_v4`, `__nh_stats_test_v6`, and `check_nhgw16`. The library expects variables such as `$h1`, `$rp12`, `$rp13`, nexthop IDs, group IDs, `MZ`, and `MZ_DELAY`.

## Control Flow
The stats path enables or selects software/hardware nexthop statistics, snapshots link and nexthop counters, sends generated traffic, snapshots again, and compares deltas. Dispatch helpers skip unsupported hardware stats. `check_nhgw16` probes whether iproute2 and kernel accept large nexthop group IDs.

## Dependencies
It depends on `ip nexthop`, counter helper functions from `lib.sh`, mausezahn traffic generation supplied by callers, and caller-defined nexthop IDs and interfaces.

## Integration Points
The library centralizes validation shared by regular and resilient nexthop multipath scripts. It links route-level nexthop object counters to lower-link traffic counters, which is the key integration between routing objects and datapath accounting.

## Risks
As a sourced helper, it can fail if callers do not define the expected variables or nexthop IDs. Hardware statistics support is optional and iproute2 feature detection can be version-dependent. Counter deltas can be affected by unrelated traffic on shared interfaces.

## Test/Build Signals
It emits `log_test`, `log_test_skip`, and `check_err` results through the caller's kselftest framework. There is no direct execution or build signal for this file alone.
