# Research: sources/linux/drivers/tee/qcomtee/primordial_obj.c

## Purpose

This file defines the static QCOMTEE primordial callback object hosted by the kernel. QTEE uses it for privileged kernel-side services: yielding, sleeping, and mapping memory objects into QTEE-visible regions.

## Important APIs/data structures

- `qcomtee_primordial_object` is the exported static callback object.
- `QCOMTEE_OBJECT_OP_MAP_REGION`, `QCOMTEE_OBJECT_OP_YIELD`, and `QCOMTEE_OBJECT_OP_SLEEP` are the supported primordial operations.
- `struct qcomtee_mapping_info` is the packed output format containing physical address, length, and permissions.
- `qcomtee_primordial_obj_dispatch()` validates and executes primordial operations.
- `qcomtee_primordial_obj_notify()` releases a produced mapping object if QTEE failed to receive it.

## Control flow

For yield, dispatch calls `cond_resched()` and records no output object. For sleep, it requires one input buffer containing at least a `u32` duration and calls `msleep()`. For map-region, it requires exactly three arguments: output buffer for mapping info, input object for a memory object, and output object for the mapping object. It calls `qcomtee_mem_object_map()`, fills the packed mapping info, sets the output object, stores the mapping object in `oic->data` for later notification cleanup, and drops the input memory object reference.

## Dependencies

The file depends on QCOMTEE argument helpers, the memory-object mapping API, Linux scheduler/delay helpers, and the core callback dispatch path in `core.c`. It assumes QTEE uses object ID `QCOMTEE_MSG_OBJECT_NS_BIT` for this static object as handled by the core.

## Integration points

`core.c` returns `qcomtee_primordial_object` when QTEE references the primordial local object ID. `mem_obj.c` provides the map implementation. The callback notify hook is called by the core after the callback response has been submitted to QTEE.

## Risks

The map-region argument validation is central to preventing arbitrary object types from being treated as memory objects. `qcomtee_mem_object_map()` is called without checking its return value in the current implementation; if it ever grows failure modes, dispatch should propagate them. Sleep duration is controlled by QTEE and can block the invoking thread, so callers should expect potentially long callback handling.

## Test/build signals

Build coverage comes with QCOMTEE. Runtime signals include successful QTEE callback requests to the primordial object for yield/sleep/map, valid mapping info returned for memory objects, and cleanup on transport failure through `notify()`. Negative tests should exercise wrong argument counts, wrong argument types, undersized mapping buffers, and invalid map objects.
