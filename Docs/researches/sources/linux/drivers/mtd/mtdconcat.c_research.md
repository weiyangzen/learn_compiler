# Research: sources/linux/drivers/mtd/mtdconcat.c

## Purpose
This file implements generic concatenation of multiple MTD devices into one larger virtual MTD. It is used by board map drivers with multiple flash banks and by virtual DT concat support.

## Important APIs/Data Structures
`struct mtd_concat` embeds the virtual `mtd_info` and a flexible array of subdevice pointers. `mtd_concat_create()` constructs an unregistered concat MTD and `mtd_concat_destroy()` frees it. Callback implementations include concat read/write/OOB, panic write, writev, erase, lock/unlock/is_locked, sync, suspend/resume, block-isbad, and block-markbad.

## Control Flow
I/O callbacks walk subdevices in order, subtracting each subdevice size until the request lands in a member, then split operations that cross boundaries. Erase first validates alignment against the virtual erase-region table, then issues per-subdevice erases. `mtd_concat_create()` validates type, flags, writesize, OOB, and callback compatibility, installs supported virtual callbacks based on subdevice master capabilities, accumulates size and bad-block stats, and merges erase-region metadata. The caller is responsible for registering the returned MTD.

## Dependencies
The implementation depends on generic MTD APIs and `<linux/mtd/concat.h>`. It calls back into subdevices through public MTD wrappers rather than directly using raw driver callbacks.

## Integration Points
Map drivers such as `sa1100-flash.c` and `sc520cdp.c` use it for multi-bank flash. `mtd_virt_concat.c` uses it for DT-described virtual devices. The returned virtual MTD then registers through `mtdcore.c` and can be partitioned or exposed to block/char users.

## Risks
Subdevices must be compatible in type, write/OOB geometry, and callback support; incompatible banks fail concat creation. Erase-region merging is complex and depends on correct region offsets and sizes. ECC statistics are approximated at the concat layer when subdevice reads report bitflips or ECC errors. Requests crossing device boundaries rely on accurate retlen/oobretlen handling.

## Test/Build Signals
This file is part of the core MTD build (`mtd-y`). Tests should cover single- and multi-boundary reads/writes, OOB operations, erase alignment across heterogeneous erase regions, bad-block propagation, panic-write support detection, and destroy cleanup.
