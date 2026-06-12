# Research: sources/linux/drivers/fpga/fpga-mgr.c

## Purpose
This file implements the FPGA manager core class and the generic programming lifecycle. It normalizes firmware, buffer, and scatter-gather image loading and calls low-level manager operations for header parsing, write initialization, data transfer, completion, status, and cleanup.

## Important APIs/Data Structures
Primary APIs include `fpga_image_info_alloc/free()`, `fpga_mgr_load()`, `fpga_mgr_get()/of_fpga_mgr_get()/put()`, `fpga_mgr_lock()/unlock()`, `__fpga_mgr_register_full()`, `__fpga_mgr_register()`, and devm variants. Manager state strings and `status_show()` expose framework state and error bits through sysfs. `struct fpga_manager` contains the low-level `mops`, private data, module owner, state, and device.

## Control Flow
`fpga_mgr_load()` selects scatterlist, mapped buffer, or firmware-name input from `struct fpga_image_info`. The load path optionally parses headers, calls `write_init`, streams data through `write` or `write_sg`, then calls `write_complete` and sets state to operating or a specific error state. SG header parsing first tries the first fragment, then copies enough fragments if the low-level parser requests more with `-EAGAIN`.

## Dependencies
The manager core depends on the firmware loader, scatterlist helpers, highmem/vmalloc page translation, device classes, IDA allocation, module references, and low-level hardware-specific `fpga_manager_ops` implementations.

## Integration Points
All hardware manager drivers in this group register through `fpga_mgr_register()` or `devm_fpga_mgr_register()`. `fpga-region.c` locks a manager and calls `fpga_mgr_load()` during region programming. OF regions fill `struct fpga_image_info` from overlay properties before invoking the region path.

## Risks
Header-size and data-size validation must prevent low-level drivers from overrunning buffers. SG conversion must handle vmalloc and linear memory correctly. Managers that only implement `write_sg` rely on the SG path, while managers that implement `write` use the mapped fast path. State is framework-maintained during programming but initial state depends on low-level `state()`.

## Test/Build Signals
Build signals include class registration as `fpga_manager` and exported registration/load symbols. Runtime signals include `/sys/class/fpga_manager/fpga*/name`, `/state`, `/status`, successful firmware requests, and KUnit manager tests from the FPGA tests Makefile.
