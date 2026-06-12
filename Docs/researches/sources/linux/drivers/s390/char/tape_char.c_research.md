# Research: sources/linux/drivers/s390/char/tape_char.c

## Purpose
`tape_char.c` provides the character-device frontend for the s390 tape driver. It allocates the tape major, creates rewinding and non-rewinding device nodes for each online tape, translates userspace reads/writes into tape requests, and implements magnetic tape ioctls.

## Important APIs/Data Structures
The file defines `tape_fops` with `read`, `write`, `unlocked_ioctl`, `open`, and `release`. `tapechar_setup_device()` registers the non-rewinding `ntibmN` and rewinding `rtibmN` tape class devices through `register_tape_dev()`. Reads and writes use the per-device `struct tape_char_data` IDAL buffer array and call the active discipline's `read_block()` or `write_block()`.

## Control Flow
Open validates the dynamic major, maps the minor to a `struct tape_device` via `tape_find_device()`, and calls `tape_open()` to transition the drive into character-use state. Reads terminate pending writes first, select fixed or variable block size, ensure IDAL buffers are sized, build a discipline-specific read request, execute it synchronously, and copy data from IDAL buffers back to userspace. Writes similarly size the block, copy user data into IDAL buffers, execute a discipline write request for each block, track residual counts, and mark that two terminating tapemarks are required after successful writes.

Release writes required tapemarks and optionally rewinds depending on the minor number, frees IDAL buffers, releases the tape state, and drops the device reference. Ioctls implement `MTIOCTOP`, `MTIOCPOS`, and `MTIOCGET`, with position-changing operations first terminating pending writes.

## Dependencies
This frontend depends on `tape.h`, `tape_std.h`, `tape_class.h`, Linux character device numbers, `mtio.h`, IDAL buffer helpers, user-copy helpers, and the generic tape request/discipline APIs.

## Integration Points
It is initialized and torn down by `tape_core.c`. `tapechar_setup_device()` is called during generic online, after minor assignment, and `tapechar_cleanup_device()` is called during offline/remove. Userspace accesses the driver through the class devices and standard tape ioctls. Backend discipline integration is via `device->discipline`.

## Risks
Tapemark accounting is subtle: reads, release, and position-changing ioctls must not leave an unterminated written file or over-write filemarks. Variable block mode uses the user count as block size, so large or small counts can trigger IDAL allocation or validation failures. Residual-count handling decides short reads/writes. The ioctl path serializes with `device->mutex`, but read/write rely on tape core state and request serialization.

## Test/Build Signals
Build coverage requires the tape class, tape core, standard helpers, and `put_user_mt*` helpers. Runtime signals include device nodes for both modes, successful exclusive open, fixed and variable block read/write behavior, correct rewinding minor behavior on close, `MTIOCGET` status fields, `MTIOCPOS` returning the backend block number, and expected failures for undersized fixed-block reads/writes.
