# Research: sources/linux/drivers/s390/char/vmur.h

## Purpose
`vmur.h` is the private header for the z/VM virtual unit record driver. It defines unit record device constants, z/VM spool file metadata layout, per-device/per-open state structures, minor-number policy, and debug/CCW helper macros.

## Important APIs/Data Structures
`struct file_control_block` models the packed z/VM SFBLOK spool descriptor. Flag macros identify held, CP dump, and in-use spool files. `struct urdev` stores ccw device state, serialization primitives, class/cdev objects, record length, VM device class, reference count, open state, and uevent work. `struct urfile` stores per-open access flags plus device and file record lengths. Constants include unit record classes, default device types, `NUM_MINORS`, `MAX_RECS_PER_IO`, `WRITE_CCW_CMD`, and `FILE_RECLEN_OFFSET`.

## Control Flow
The header has no runtime control flow. It defines the data carried through `vmur.c` probe, online, open, I/O, uevent, and remove paths.

## Dependencies
It depends on Linux refcount and workqueue types, plus ccw structures supplied by the implementation includes. The SFBLOK layout depends on z/VM spool metadata format and packed field ordering.

## Integration Points
`vmur.c` includes this header for all device state and constants. `CCWDEV_CU_DI()` helps build the ccw match table with record length encoded in `driver_info`. The structures bridge z/VM diagnose results, ccw device state, class device publication, and file operations.

## Risks
The packed spool file control block is an external z/VM ABI; field offset changes would corrupt record-length, status, and class parsing. `NUM_MINORS` maps every possible 16-bit devno directly and must stay aligned with `alloc_chrdev_region()` usage. The fixed `MAX_RECS_PER_IO` limit keeps channel programs within one page; changing it affects memory and hardware I/O assumptions.

## Test/Build Signals
Build validation is through `vmur.c` compiling with all structure fields and constants. Runtime validation includes correct reader/punch/printer detection, correct sysfs record length, held-file rejection, CP dump record length handling, and bounded write channel programs.
