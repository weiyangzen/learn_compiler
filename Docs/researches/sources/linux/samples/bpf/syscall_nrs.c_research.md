# Research: sources/linux/samples/bpf/syscall_nrs.c

## Purpose
Generates preprocessor definitions for selected syscall numbers through kbuild's offsets/filechk mechanism.

## Important APIs/Data Structures
Uses `DEFINE` and `COMMENT` from `linux/kbuild.h`, macro `SYSNR(_NR)`, and function `syscall_defines`.

## Control Flow
The function emits definitions for `__NR_write`, `__NR_read`, and conditionally `__NR_mmap2` or `__NR_mmap`. The BPF Makefile builds assembly and transforms it into `syscall_nrs.h`.

## Dependencies
Depends on UAPI syscall-number headers and kbuild offset-generation macros.

## Integration Points
`samples/bpf/Makefile` has a rule to generate `$(obj)/syscall_nrs.h` from `syscall_nrs.s`; other BPF samples can include that generated header.

## Risks
Only a small syscall subset is emitted. Architecture-specific availability is handled with `#ifdef`, but consumers must handle missing defines.

## Test/Build Signals
Successful BPF sample build should generate `syscall_nrs.h` without missing syscall macro errors.
