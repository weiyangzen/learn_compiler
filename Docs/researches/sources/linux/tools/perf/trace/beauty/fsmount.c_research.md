# Research: sources/linux/tools/perf/trace/beauty/fsmount.c

## Purpose
This file formats `fsmount` flags and mount attribute flags for perf trace.

## Important APIs/data structures
`fsmount__scnprintf_flags()` includes generated `fsmount_arrays.c` and defines `strarray__fsmount_flags`. `fsmount__scnprintf_attr_flags()` includes generated `fsmount_attr_arrays.c`, defines `strarray__fsmount_attr_flags`, and handles `MOUNT_ATTR_RELATIME` specially because it is encoded as zero within the atime mask.

## Control flow
The public `syscall_arg__scnprintf_fsmount_flags()` delegates to the generated FSMOUNT flag table. The attr formatter first prints non-atime flags through the generated table when present, then checks whether the atime bits equal `MOUNT_ATTR_RELATIME` and appends `RELATIME` with optional prefix.

## Dependencies
It depends on `beauty.h`, `<sys/mount.h>`, `<linux/log2.h>`, generated fsmount arrays, and local fallbacks for `MOUNT_ATTR__ATIME` and `MOUNT_ATTR_RELATIME`.

## Integration points
`beauty.h` exposes `SCA_FSMOUNT_FLAGS` and `SCA_FSMOUNT_ATTR_FLAGS` for syscall argument tables handling `fsmount` and related mount API attributes.

## Risks
Zero-valued flags are hard to represent in bit tables, so `RELATIME` requires special handling. The current logic can print only what the generated arrays know; newer mount attributes become numeric or omitted until regenerated.

## Test/build signals
Build success requires the generated arrays. Runtime validation is symbolic printing of FSMOUNT flags and mount attributes, including the zero-valued `MOUNT_ATTR_RELATIME` case.
