# Research: sources/linux/drivers/usb/mon/mon_stat.c

## Purpose
This file implements the simple usbmon stat/debug reader, exposed as the `s` debugfs file for a monitor bus. It snapshots internal usbmon counters rather than USB traffic payloads.

## Important APIs and Data Structures
`struct snap` stores a fixed-size formatted string and length. `mon_fops_stat` exposes open, read, and release methods for debugfs files whose inode private data is a `struct mon_bus`.

## Control Flow
`mon_stat_open()` allocates a `snap`, reads `nreaders`, `cnt_events`, and `cnt_text_lost` from the target `mon_bus`, formats them into the snapshot buffer, and stores it as file private data. Reads use `simple_read_from_buffer()`. Release frees the snapshot.

## Dependencies
The file depends on debugfs-style file private data, USB monitor internal structures from `usb_mon.h`, user-copy helpers, and normal Linux file operations.

## Integration Points
`mon_text_add()` creates the stat files alongside text monitor files and points them at `mon_fops_stat`. The counters are updated by `mon_main.c` during event dispatch and by `mon_text.c` when text events are lost.

## Risks
The source comment explicitly notes that this reader does not take locks while snapshotting counters, so values are diagnostic only. Access should remain protected because counters reflect monitor activity and the broader usbmon interface can expose traffic.

## Test and Build Signals
Build success requires `mon_fops_stat` to satisfy the extern declared in `usb_mon.h`. Runtime signals include readable `0s`, `1s`, and similar files under debugfs with a line containing `nreaders`, `events`, and `text_lost`.
