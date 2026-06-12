# Research: sources/linux/drivers/s390/char/tape_std.c

## Purpose
`tape_std.c` implements standard IBM tape command helpers shared by tape disciplines. It builds CCW channel programs for assignment, unassignment, block ID reads, tapemark termination, common `MTIOCTOP` operations, block read/write, compression mode setting, and end-of-volume handling.

## Important APIs/Data Structures
Public functions include `tape_std_assign()`, `tape_std_unassign()`, `tape_std_read_block_id()`, `tape_std_terminate_write()`, many `tape_std_mt*()` handlers, `tape_std_read_block()`, `tape_std_write_block()`, and `tape_std_process_eov()`. Internally, `tape_std_assign_timeout()` cancels a potentially stuck assign request. Most helpers allocate `struct tape_request` objects and fill CCWs using the inline builders from `tape.h`.

## Control Flow
Non-positioning helpers allocate a request, set `request->op`, append `MODE_SET_DB` or command CCWs, execute through `tape_do_io()` or `tape_do_io_interruptible()`, and free the request. Assignment uses a two-second timer to cancel a stuck assign. Standard motion commands create repeated CCWs for file/block spacing and tapemark writes. `MTBSF` and `MTFSFM` add corrective one-record spacing after the primary operation. `MTEOM` rewinds and scans for the logical end-of-volume marker. Block read/write builders use the device IDAL buffer array to create data-chained IDAL CCWs.

## Dependencies
This file depends on generic tape request execution, standard CCW command constants from `tape_std.h`, IDAL buffers, s390 DMA address helpers, timers, and Linux tape ioctl operation numbers.

## Integration Points
`tape_3490.c` maps most of its `MT*` operation table directly to these helpers and uses the read/write request builders in its discipline. `tape_char.c` calls `tape_std_terminate_write()` and may invoke `tape_std_process_eov()` through the discipline after `-ENOSPC`.

## Risks
The helpers encode hardware command ordering. Incorrect command chaining or mode-set placement can break real tape operations. Tapemark termination and end-of-volume handling are user-data integrity paths. `MTRETEN` intentionally ignores the result of the forward-space loop before rewinding. Assignment timeout cancellation interacts with the generic request queue and must not leave a request active after the timer is deleted.

## Test/Build Signals
Build signals include exported symbols resolving for the 3490 discipline. Runtime signals include successful assign/unassign during online/offline, working block-size changes, read/write CCWs using the configured IDAL size, correct `MTFSF`/`MTBSF`/`MTWEOF` behavior, compression bit changes in the mode-set byte, sane `MTEOM` positioning, and expected handling of physical end-of-volume writes.
