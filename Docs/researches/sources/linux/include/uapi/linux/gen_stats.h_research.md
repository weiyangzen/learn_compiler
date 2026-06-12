# Research: sources/linux/include/uapi/linux/gen_stats.h

## Purpose
This header defines generic traffic-control statistics records shared between kernel networking code and user space. It gives netlink users a stable layout for byte/packet counters, rate estimators, queue counters, and estimator sampling parameters.

## Important APIs and Data Structures
The `TCA_STATS_*` enum names nested stats attributes and `TCA_STATS_MAX` exposes the highest valid attribute. `struct gnet_stats_basic`, `gnet_stats_rate_est`, `gnet_stats_rate_est64`, `gnet_stats_queue`, and `gnet_estimator` carry packet/byte totals, bit and packet rates, backlog/drop/requeue counters, and estimator interval/ewma settings.

## Control Flow
The file has no executable code. ABI flow is attribute-oriented: a qdisc/class/action dump advertises selected `TCA_STATS_*` attributes, user space decodes the associated `gnet_stats_*` payload, and estimator configuration is supplied or returned through `struct gnet_estimator`.

## Dependencies
It depends only on `<linux/types.h>` for fixed-width UAPI integer types.

## Integration Points
The definitions are consumed by rtnetlink traffic-control tooling and kernel subsystems that report qdisc, classifier, or action statistics. The structs are meant to be embedded as netlink attribute payloads.

## Risks
Counters are ABI data, so field widths and alignment must remain stable. Consumers must distinguish 32-bit rate estimates from `gnet_stats_rate_est64` and should not assume all stats attributes appear in every message.

## Test and Build Signals
Header build coverage comes from UAPI include checks and networking tools that include traffic-control headers. Runtime signals include successful `tc` stats dumps with sane byte/packet totals, queue drops, backlog, and optional estimator values.
