# Research: sources/linux/net/netfilter/nf_conntrack_timestamp.c

## Purpose
This small file initializes the per-network-namespace default for conntrack timestamping from a module parameter.

## Important APIs/Data Structures
- `nf_ct_tstamp` is the module parameter backing `tstamp`.
- `nf_conntrack_tstamp_pernet_init()` copies the global module parameter into `net->ct.sysctl_tstamp`.
- `MODULE_PARM_DESC()` documents timestamping as connection tracking flow timestamping.

## Control Flow
There is no packet path. During per-net conntrack setup, `nf_conntrack_tstamp_pernet_init()` sets the namespace sysctl default based on the module parameter value. Later sysctl handling in the standalone module can expose and update the per-net setting when timestamp support is enabled.

## Dependencies
Dependencies include conntrack core namespace state, conntrack timestamp extension headers, module parameter support, and optional sysctl exposure elsewhere.

## Integration Points
`nf_conntrack_standalone.c` displays timestamp delta in procfs when timestamp extensions are present and binds `nf_conntrack_timestamp` sysctl to `net->ct.sysctl_tstamp`. Conntrack allocation code uses the per-net sysctl to decide whether timestamp extensions are created.

## Risks
The module parameter only seeds per-net defaults; existing namespaces or flows are not retroactively changed by this function. Actual timestamp extension allocation is outside this file, so behavior depends on integration with conntrack core.

## Test/Build Signals
Tests should verify module parameter parsing, per-net default propagation, sysctl visibility when configured, procfs `delta-time` output for timestamped flows, and disabled-by-default behavior when `tstamp=0`.
