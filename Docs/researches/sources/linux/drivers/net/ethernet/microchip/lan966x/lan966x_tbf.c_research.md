# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_tbf.c

## Purpose

`lan966x_tbf.c` implements hardware offload for the Token Bucket Filter qdisc on LAN966x scheduler elements. It programs committed information rate and burst settings either at the whole-port scheduler element or at an individual traffic-class queue scheduler element.

## Important APIs/Data Structures

- `lan966x_tbf_add()` handles `TC_TBF_REPLACE` requests.
- `lan966x_tbf_del()` handles `TC_TBF_DESTROY` requests.
- `struct tc_tbf_qopt_offload` provides parent handle, byte rate, and max burst size.
- Scheduler element IDs are derived from `SE_IDX_PORT`, `SE_IDX_QUEUE`, `port->chip_port`, `NUM_PRIO_QUEUES`, and optional queue index.
- Hardware programming uses `QSYS_SE_CFG()` and `QSYS_CIR_CFG()` fields.

## Control Flow

Both add and delete first decide whether the TBF is root-attached (`TC_H_ROOT`) or queue-attached. Queue-attached TBF derives `queue = TC_H_MIN(qopt->parent) - 1` and rejects queue IDs outside `NUM_PRIO_QUEUES` with `-EOPNOTSUPP`.

For add, the code translates the byte-per-second TC rate into kilobits per second, then into the hardware rate unit of 100 kbps. The burst size is translated into the hardware burst unit of 4 KiB. Both rate and burst are rounded up and forced to at least one unit to avoid programming zero. The function rejects values wider than the 15-bit CIR rate field or 6-bit burst field.

Add then disables AVB mode for the selected scheduler element, enables frame mode, and writes CIR rate/burst. Delete clears frame mode and writes zero CIR rate/burst for the same selected scheduler element.

## Dependencies

- `lan966x_main.h` for scheduler constants, port structures, register accessors, and qdisc declarations.
- TC handle helpers such as `TC_H_ROOT` and `TC_H_MIN`.
- Generated QSYS scheduler register macros from `lan966x_regs.h`.

## Integration Points

- `lan966x_tc.c` dispatches `TC_SETUP_QDISC_TBF` replace/destroy commands to this file.
- The same QSYS scheduler element table is also used by CBS, ETS, MQPRIO, and TAPRIO features, so scheduler-mode interactions must be coordinated by higher-level qdisc usage.
- Port-level TBF shapes the aggregate port scheduler element, while queue-level TBF shapes a specific priority queue beneath that port.

## Risks

- Rate conversion uses integer division before rounding to hardware units; very small rates are rounded to the minimum nonzero unit.
- Hardware field limits are enforced after conversion, so high user rates or bursts return `-EINVAL`.
- Queue selection depends on the TC parent handle; malformed or unexpected handles can map to the wrong queue if not filtered by the TC core.
- Delete resets the same frame mode bits used by add; if another offload shares the scheduler element, deletion can disturb it.

## Test/Build Signals

- Build signal: `struct tc_tbf_qopt_offload`, TC handle helpers, and QSYS field macros must resolve.
- Tests should add/delete root TBF and queue TBF on valid queues, then verify `QSYS_CIR_CFG` and `QSYS_SE_CFG`.
- Negative tests should cover queue indices at and above `NUM_PRIO_QUEUES`, rates beyond the CIR field, and bursts beyond the burst field.
- Traffic tests should confirm observed shaping is consistent with 100 kbps and 4 KiB hardware granularity.
