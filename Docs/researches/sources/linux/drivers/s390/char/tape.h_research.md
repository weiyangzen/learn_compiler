# Research: sources/linux/drivers/s390/char/tape.h

## Purpose
`tape.h` is the shared internal contract for the s390 channel-attached tape driver. It defines the common state model, request representation, discipline interface, tape device object, debug helpers, frontend prototypes, and CCW construction helpers used by the tape core, character frontend, proc view, standard command helpers, and the 3490 discipline.

## Important APIs/Data Structures
Important enums include `enum tape_medium_state`, `enum tape_state`, `enum tape_op`, and `enum tape_request_status`. `struct tape_request` represents one channel program with CCW pointers, DMA data, status, callbacks, operation type, residual count, and saved interrupt status. `struct tape_discipline` is the backend vtable for setup, cleanup, interrupt decoding, read/write request construction, end-of-volume handling, and `MTIOCTOP` command dispatch. `struct tape_device` owns the ccw device pointer, tape class devices, mutex, request queue, wait queues, state, medium state, minor assignment, block size data, long-busy timer, and delayed-next-request work.

The header also declares core APIs such as `tape_generic_probe()`, `tape_generic_online()`, `tape_alloc_request()`, `tape_do_io*()`, `tape_cancel_io()`, `tape_mtop()`, and frontend lifecycle functions. Inline helpers build chained CCWs, data-chained CCWs, IDAL CCWs, and final command CCWs.

## Control Flow
There is no standalone runtime flow in this header. The intended flow is that a ccw discipline probes a device through the generic tape core, moves it online with a `struct tape_discipline`, queues `struct tape_request` objects through `tape_do_io*()`, and lets the discipline classify interrupts into `TAPE_IO_*` outcomes.

## Dependencies
The contract depends on s390 ccw device APIs, debug feature support, IDAL buffers, Linux `mtio.h`, wait queues, workqueues, timers, modules, and the character device frontend. It also relies on common tape command definitions from `tape_std.h` for many callers.

## Integration Points
Every listed tape implementation file includes this header. The ccw driver side uses `tape_generic_probe/remove/online/offline`; the character frontend uses `tape_open()`, `tape_release()`, `tape_mtop()`, and block I/O request builders; the 3490 discipline fills `struct tape_discipline`; proc and sysfs reporting consume the state and verbose arrays.

## Risks
This header is a cross-file ABI inside the tape driver; changes to enum ordering, request status semantics, or `struct tape_device` fields affect all tape components. The CCW helper inlines directly encode command chaining and DMA address conversion rules, so small flag mistakes can produce hardware I/O failures. Request callback ownership and device reference-count ownership are documented mostly by convention.

## Test/Build Signals
Build signals are broad: all tape files must compile with consistent prototypes and structure fields. Runtime validation appears indirectly through successful 3490 probe/online, correct character device creation, successful read/write/ioctl requests, expected `/proc/tapedevices` and sysfs state output, and clean request teardown after cancellation or device removal.
