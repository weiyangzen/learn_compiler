# Research: sources/linux/block/Kconfig.iosched

## Purpose
This file defines the block layer's I/O scheduler selection menu. It exposes the multiqueue deadline scheduler, Kyber, BFQ, and BFQ's optional hierarchical cgroup support and debug counters.

## Important APIs/Data Structures
- Scheduler symbols: `MQ_IOSCHED_DEADLINE`, `MQ_IOSCHED_KYBER`, and `IOSCHED_BFQ`.
- BFQ extensions: `BFQ_GROUP_IOSCHED` and `BFQ_CGROUP_DEBUG`.
- `select BLK_ICQ` for BFQ and `select BLK_CGROUP_RWSTAT` for hierarchical BFQ support connect scheduler choices to block-layer infrastructure.

## Control Flow
Kconfig resolves this menu declaratively:
- Each scheduler is a `tristate`, so it can be built-in, modular, or disabled.
- `BFQ_GROUP_IOSCHED` only appears when both `IOSCHED_BFQ` and `BLK_CGROUP` are enabled.
- `BFQ_CGROUP_DEBUG` is a dependent debug switch layered on top of hierarchical BFQ support.

## Dependencies
- Included from `sources/linux/block/Kconfig`.
- Its symbols are consumed by `sources/linux/block/Makefile` and by conditional compilation in BFQ sources such as `bfq-cgroup.c`.
- Depends on broader cgroup and block infrastructure symbols defined elsewhere in the kernel config tree.

## Integration Points
- Controls whether `mq-deadline.o`, `kyber-iosched.o`, and the BFQ composite object are linked into the kernel.
- BFQ cgroup and debug symbols map directly to code paths guarded by `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG`.
- The help text points to BFQ documentation, making this file the user-facing entry to that scheduler stack.

## Risks
- Disabling or modularizing a scheduler changes default request ordering and can materially alter I/O behavior.
- BFQ's hierarchical and debug modes pull in extra accounting state; those dependencies must stay aligned with source guards in `bfq-cgroup.c`.
- Because the menu mixes `tristate` and `bool`, downstream Makefile logic must preserve correct link combinations.

## Test/Build Signals
- Configuration UI should show the menu entries only when prerequisites are met.
- Build validation is straightforward: the corresponding scheduler objects should be included or excluded according to the selected `CONFIG_*` values.
- Runtime confirmation comes from available elevator choices and BFQ cgroup files when the related options are enabled.
