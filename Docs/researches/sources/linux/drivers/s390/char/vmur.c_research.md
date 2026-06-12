# Research: sources/linux/drivers/s390/char/vmur.c

## Purpose
`vmur.c` implements the z/VM virtual unit record character driver for virtual readers, punches, and printers. It maps character-device minors directly to z/VM device numbers, reads virtual reader spool files through diagnose 0x14, and writes punch/printer records through CCW write channel programs.

## Important APIs/Data Structures
The driver uses `struct urdev` for each ccw unit record device and `struct urfile` for each open file. `ur_ids[]` matches default z/VM reader/punch and printer control-unit types and stores write record length in `driver_info`. `ur_driver` is the ccw driver. `ur_fops` implements open, release, read, write, and llseek. Supporting helpers build write CCWs, run synchronous ccw I/O, read spool file descriptors, and validate reader state.

## Control Flow
Module init requires z/VM, registers debug, the `vmur` class, the ccw driver, and a 65536-minor character range. Probe allocates `urdev`, adds a `reclen` sysfs attribute, validates the virtual device class with diagnose 0x210, stores driver data, and installs the interrupt handler. Online creates the cdev and class device named for reader, punch, or printer.

Open maps the minor to a ccw device by bus ID, enforces single-open semantics, rejects read/write mode mismatches against the z/VM unit record class, validates reader spool state, and records the input file record length if applicable. Reads serialize on `io_mutex`, position/read spool pages with diagnose 0x14, optionally writes the file record length into the spool data block, and copies pages to userspace. Writes validate record-size multiples, cap one write to `MAX_RECS_PER_IO`, build a chained write CCW program from user records, start synchronous ccw I/O, and return the written byte count or saved interrupt error.

## Dependencies
The file depends on z/VM detection, s390 ccw device APIs, diagnose 0x14 and 0x210 helpers, debug feature APIs, Linux cdev/class/device APIs, completions, mutexes, spinlocks, wait queues, DMA-capable allocation, and user-copy helpers.

## Integration Points
The ccw subsystem probes and online/offline manages unit record devices. Userspace accesses `/dev/vmrdr-*`, `/dev/vmpun-*`, or `/dev/vmprt-*` class devices. `vmur.h` supplies shared structures and constants. Unsolicited device-end interrupts emit `EVENT=unsol_de` uevents so userspace can detect reader readiness changes.

## Risks
Minor-to-device-number mapping is simple but exposes the full 16-bit minor space. Single-open and reference counting protect device lifetime across offline/remove, but force-offline during removal must cancel pending uevent work correctly. Reader verification opens the top spool file and refuses held files. Write I/O allocates one buffer per record and must free partial channel programs on user-copy or allocation failure. Seeking is only valid for reader files and only on page boundaries.

## Test/Build Signals
Build coverage requires ccw, z/VM diagnose, and class/cdev APIs. Runtime signals include refusal to load outside z/VM, sysfs `reclen` on probed devices, class devices appearing on online, successful reader reads with correct EOF behavior, punch/printer writes rejecting non-multiple record lengths, unsolicited-ready uevents, busy behavior for second opens, and clean offline/remove without leaked references.
