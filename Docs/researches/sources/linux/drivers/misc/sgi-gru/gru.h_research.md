# Research: sources/linux/drivers/misc/sgi-gru/gru.h

## Purpose
Defines public architectural constants, resource information structures, statistics, and user option bits for the SGI GRU driver.

## Important APIs/Data Structures
Defines cache-line, handle-stride, control-block/data-segment offsets, `GRU_GSEG_PAGESIZE`, `struct gru_chiplet_info`, `struct gru_gseg_statistics`, and TLB-miss option flags such as `GRU_OPT_MISS_USER_POLL`, `GRU_OPT_MISS_FMM_INTR`, and `GRU_OPT_MISS_FMM_POLL`.

## Control Flow
No runtime control flow is present. The constants shape mmap alignment, resource accounting, ioctl request handling, and user-visible statistics across GRU files.

## Dependencies
Has an explicit architecture dependency on `CONFIG_X86_64`; other architectures hit a preprocessor error.

## Integration Points
Included by GRU file, fault, dump, handle, and instruction code. Userspace-facing request structures outside this listed file refer to these option and statistics concepts.

## Risks
Changing sizes or option masks affects hardware mapping assumptions and userspace libraries. The `GRU_GSEG_PAGESIZE` comment suggests historical uncertainty, so alignment-sensitive changes require hardware validation.

## Test/Build Signals
Build validates x86_64-only assumptions. Runtime signals include mmap alignment checks and ioctl option handling in `grufile.c` and `grufault.c`.
