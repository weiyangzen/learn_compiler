# Research: sources/linux/arch/sparc/include/uapi/asm/stat.h

## Purpose
Defines SPARC `stat` and `stat64` structure layouts for 32-bit and 64-bit userspace ABIs.

## Important APIs/Data Structures
- `struct stat` and `struct stat64` are both exported, with markedly different field widths and padding between 32-bit and 64-bit paths.
- `STAT_HAVE_NSEC` is defined on 32-bit builds to indicate nanosecond timestamp fields.

## Control Flow
No executable flow; these structures are populated by filesystem/stat syscalls and interpreted by libc/applications.

## Dependencies
Depends on `<linux/types.h>`.

## Integration Points
Consumed by file-status syscalls and userspace wrappers, and must align with the architecture’s syscall marshalling code.

## Risks
Very high ABI sensitivity because device numbers, inode widths, timestamps, and padding differ significantly across ABIs. Any mismatch leads to silent data corruption in userspace stat results.

## Test/Build Signals
Build signal is compatible structure layout under both SPARC ABIs.
