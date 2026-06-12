# Research: sources/linux/drivers/s390/block/dasd_int.h

## Purpose
`dasd_int.h` is the private integration contract for the s390 DASD driver family. It defines request, device, block, discipline, path, profile, formatting, and helper interfaces shared by the DASD core, ECKD/FBA/DIAG disciplines, ioctl handling, proc/debug reporting, error recovery, and gendisk glue.

## Important APIs/Data Structures
The most important structures are `struct dasd_ccw_req` for channel-program requests, `struct dasd_discipline` for device-type callbacks, `struct dasd_device` for CCW/device state, `struct dasd_block` for block-layer state, `struct dasd_profile` for statistics, and `struct dasd_path` for per-channel-path state. It also defines request status constants, stop bits, per-device flags, EER triggers, path masks, format list entries, copy-pair metadata, and queue helpers.

The header declares core APIs for allocation, state transitions, CCW queueing, timers, request sleep/wakeup, generic CCW-device probe/remove/online/offline paths, devmap lookup, gendisk management, ioctl dispatch, proc setup, error recovery, extended error reporting, and inline path-state manipulation.

## Control Flow
The header itself has no top-level runtime flow, but it encodes the DASD driver state machine. A `ccw_device` is mapped to a `dasd_device`, a discipline validates it, the device transitions through known/basic/ready/online states, a `dasd_block` owns blk-mq-visible state, and `struct dasd_ccw_req` objects move through filled, queued, in-I/O, done, error, ERP, or failed states. Inline helpers mutate path masks for operational, nonpreferred, cable, CUIR, IFCC, HPF, FC security, and verification conditions.

## Dependencies
The contract depends on Linux block, blk-mq, timer, workqueue, debugfs, kobject, seq_file, and CCW/CIO types, plus s390 DASD UAPI structures from `linux/dasd_mod.h`. Discipline implementations depend on this header to share request allocation and state-machine semantics without exposing them as public kernel API.

## Integration Points
Every file in the DASD block driver stack includes or relies on this header. `dasd_genhd.c` uses `struct dasd_block` and gendisk prototypes, `dasd_ioctl.c` uses discipline hooks and format/info data, `dasd_proc.c` reads devices/profiles, and discipline files implement `struct dasd_discipline` callbacks declared here.

## Risks
This is a high-blast-radius private ABI: changing fields, status values, flags, or callback semantics affects multiple DASD disciplines and core paths. Many inline path helpers update bit masks without external locking, so callers must already hold the right device serialization. Request status and stop-bit meanings are coupled to error recovery and timeout logic; casual renumbering would silently corrupt behavior.

## Test/Build Signals
Build validation requires all DASD objects to compile together because this header declares cross-file symbols. Runtime signals include successful DASD probe/online/offline cycles, stable path reporting, request completion and ERP behavior under injected I/O errors, correct proc/debug output, and no mismatches between discipline callbacks and core expectations.
