# Research: sources/linux/drivers/s390/cio/vfio_ccw_private.h

## Purpose
`vfio_ccw_private.h` centralizes vfio-ccw internal structures, region interfaces, state/event enums, FSM dispatch, global objects, and debug macros shared by the driver, ops, FSM, tracing, and channel-program translation code.

## Important APIs/Data Structures
The main structures are `struct vfio_ccw_private`, `struct vfio_ccw_parent`, `struct vfio_ccw_region`, `struct vfio_ccw_regops`, and `struct vfio_ccw_crw`. It declares region registration helpers, work handlers, `vfio_ccw_sch_quiesce()`, the external `vfio_ccw_mdev_driver`, `vfio_ccw_jumptable`, and `vfio_ccw_fsm_event()`. Offset macros map VFIO file offsets to region indexes.

## Control Flow
The inline `vfio_ccw_fsm_event()` traces the current subchannel, state, and event, then invokes the state/event cell in `vfio_ccw_jumptable`. Region helpers allow optional region providers to append VFIO regions beyond the base config region.

## Dependencies
The header pulls in Linux completion, eventfd, workqueue, VFIO, mdev, and `linux/vfio_ccw.h`, plus s390 CRW/debug and local CSS/channel-program declarations.

## Integration Points
Every vfio-ccw implementation file depends on this header for shared state. `vfio_ccw_private` embeds the VFIO core device, current channel program, eventfd triggers, region pointers, IRB/SCSW state, and work structs.

## Risks
Enum ordering must match the FSM jump table dimensions. Offset macros define region ABI layout. Since `vfio_ccw_private` is shared across interrupt, workqueue, and userspace paths, lock ownership around `io_mutex`, subchannel locks, and queue work matters.

## Test/Build Signals
Compilation validates structure visibility and enum/table dimensions. Runtime signals include tracepoint records from `vfio_ccw_fsm_event()`, correct region dispatch offsets, and stable state transitions across open, I/O, interrupt, close, and not-operational paths.
