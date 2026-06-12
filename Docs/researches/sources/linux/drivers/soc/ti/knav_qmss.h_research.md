# Research: sources/linux/drivers/soc/ti/knav_qmss.h

## Purpose
Defines the internal Keystone Navigator QMSS data model shared between the queue manager and accumulator implementations. It centralizes register layouts, constants, queue/range/pool state, PDSP state, and range operation hooks.

## Important APIs/Data Structures
Important structures include `knav_device`, `knav_qmgr_info`, `knav_range_info`, `knav_range_ops`, `knav_queue_inst`, `knav_queue`, `knav_region`, `knav_pool`, `knav_pdsp_info`, `knav_acc_info`, and `knav_acc_channel`. The header declares `knav_init_acc_range` and `knav_queue_notify`, plus iterator macros for regions, pools, queue ranges, PDSPs, and queue managers.

## Control Flow
This header has no runtime flow by itself, but it defines how `knav_qmss_queue.c` discovers queue ranges and installs range operations, and how `knav_qmss_acc.c` plugs accumulator-backed notification behavior into those operations. `knav_find_pdsp` provides the local lookup used when an accumulator range references a PDSP ID.

## Dependencies
Depends on Linux list and percpu primitives and on public QMSS definitions such as `knav_queue_notify_fn`. The register and bit definitions are consumed only by the local QMSS C files in this subset.

## Integration Points
The queue manager file owns `struct knav_device` and queue/pool lifecycle, while the accumulator file fills `struct knav_range_ops` for ranges with an `accumulator` property. Public client-facing APIs are declared outside this private header, but their handles map to the structures defined here.

## Risks
Because this header captures hardware constants such as accumulator entry width, descriptor masks, channel limits, and register offsets, mismatches affect both interrupt delivery and descriptor ownership. The pointer-arithmetic macros assume `inst_shift` and range base instance fields are initialized correctly by the queue file.

## Test/Build Signals
Build coverage comes from compiling both `knav_qmss_queue.c` and `knav_qmss_acc.c`. Functional signals are successful accumulator range initialization, queue notification delivery, descriptor pool accounting, and absence of out-of-range PDSP/channel errors.
