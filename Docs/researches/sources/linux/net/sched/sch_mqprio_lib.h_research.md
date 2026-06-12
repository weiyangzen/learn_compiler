# Research: sources/linux/net/sched/sch_mqprio_lib.h

## Purpose

`sch_mqprio_lib.h` declares shared mqprio helper APIs for qdiscs that validate, reconstruct, or convert `tc_mqprio_qopt` traffic-class settings.

## Important APIs/Data Structures

- Forward declarations: `struct net_device`, `struct netlink_ext_ack`, and `struct tc_mqprio_qopt`.
- `mqprio_validate_qopt()` validates qopt priority maps and optional queue ranges.
- `mqprio_qopt_reconstruct()` fills a qopt from current netdevice TC state.
- `mqprio_fp_to_offload()` converts per-TC frame-preemption values into `struct tc_mqprio_qopt_offload`.

## Control Flow

This header has no runtime control flow. It provides compile-time declarations and includes `<linux/types.h>` for fixed-width types used in function signatures.

## Dependencies

- The function declarations depend on traffic-control constants such as `TC_QOPT_MAX_QUEUE` and the offload struct type being visible to includers through scheduler headers.
- Implementations are in `sch_mqprio_lib.c`.

## Integration Points

- `sch_mqprio.c` includes this header directly.
- Other qdiscs with mqprio-compatible qopt semantics can include it to share validation and offload conversion instead of duplicating ABI checks.

## Risks

- The header references `TC_QOPT_MAX_QUEUE` and `struct tc_mqprio_qopt_offload` without declaring them locally; includers must include the proper traffic-control headers first or indirectly.
- Signature changes here affect multiple scheduler modules using shared mqprio logic.

## Test/Build Signals

- Header compile coverage comes from building `sch_mqprio.c` and `sch_mqprio_lib.c`.
- A build failure around unknown `TC_QOPT_MAX_QUEUE` or `tc_mqprio_qopt_offload` indicates include-order or header dependency drift.
