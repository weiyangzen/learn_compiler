# Research: sources/linux/net/ipv4/metrics.c

## Purpose
Converts rtnetlink route metric attributes into `dst_metrics` used by IPv4 FIB routes. It validates metric attribute types, value widths, congestion-control names, feature masks, and clamps metrics with protocol-specific maximums.

## Important APIs/Data Structures
The main public API is `ip_fib_metrics_init(struct nlattr *fc_mx, int fc_mx_len, struct netlink_ext_ack *extack)`, which returns either default metrics, newly allocated metrics, or an `ERR_PTR`. Internal `ip_metrics_convert` fills the `metrics[]` array. Important data includes `RTAX_*` metric indexes, `TCP_CA_NAME_MAX`, `DST_FEATURE_ECN_CA`, and `dst_default_metrics`.

## Control Flow
If no metric attribute block is supplied, `ip_fib_metrics_init` returns the shared default metrics. Otherwise it allocates `struct dst_metrics`, walks every nested attribute, validates the `RTAX` type, handles `RTAX_CC_ALGO` as a string lookup through TCP congestion-control infrastructure, validates all other values as `u32`, clamps `ADVMSS`, `MTU`, and `HOPLIMIT`, rejects unknown `RTAX_FEATURES` bits, and finally sets refcount one on success.

## Dependencies
Depends on netlink attribute parsing, nospec array-index hardening, TCP congestion-control lookup via `tcp_ca_get_key_by_name`, route metric constants, `struct dst_metrics`, and netlink extended ACK messages.

## Integration Points
Called from IPv4 route/FIB configuration paths when userspace supplies `RTA_METRICS`. The returned metrics attach to route entries and influence TCP behavior, MTU/MSS decisions, hoplimit handling, and per-route feature flags.

## Risks
Incorrect validation can accept malformed netlink data from privileged route-management tools. `RTAX_CC_ALGO` has a non-u32 payload while other metrics require exactly `sizeof(u32)`, making type-specific parsing important. Feature-mask mistakes can enable unsupported route behavior. Allocation failures and conversion errors must return clean `ERR_PTR` values without leaking the metrics object.

## Test/Build Signals
Build signal is normal IPv4 FIB compilation. Runtime tests should cover route add/change with valid metrics, invalid metric type, wrong payload length, unknown congestion-control algorithm, feature mask rejection, ECN-capable congestion-control feature propagation, and clamping of MTU/MSS/hoplimit values.
