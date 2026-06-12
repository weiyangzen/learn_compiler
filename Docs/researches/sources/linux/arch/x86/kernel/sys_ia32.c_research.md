# Research: sources/linux/arch/x86/kernel/sys_ia32.c

## Purpose
Implements 32-bit compatibility syscall wrappers on x86-64, mainly for ABI translation of argument sizes, structure layouts, and legacy calling conventions.

## Important APIs and Data Structures
- Simple wrappers like `ia32_truncate64`, `ia32_pread64`, `ia32_fallocate`, and related functions rebuild 64-bit offsets from 32-bit halves.
- `cp_stat64()` translates `struct kstat` into the IA32 `struct stat64` layout.
- `ia32_mmap` handles the old memory-argument-block form of `mmap`.
- `ia32_clone` maps the legacy 32-bit clone ABI into `kernel_clone_args`.

## Control Flow
Most syscalls are straightforward wrappers: they reassemble split high/low arguments and forward to the native `ksys_*` implementation. The stat-family wrappers first fetch a `kstat` via VFS helpers, then marshal fields carefully into the compat user layout with guarded user writes. `ia32_mmap` copies the packed argument block from userspace, validates page alignment of the offset, and forwards to `ksys_mmap_pgoff()`. `ia32_clone` translates the legacy positional arguments into the modern clone-args structure and calls `kernel_clone()`.

## Dependencies
Depends on the compat syscall framework, VFS/stat helpers, native syscall entry points, user-access helpers, and x86 IA32 ABI definitions.

## Integration Points
This file is the arch-specific bridge between IA32 user programs and the native 64-bit kernel implementations. It complements other compat code such as signal, TLS, and memory-layout support.

## Risks
ABI translation bugs here lead to silent data truncation or layout corruption in old 32-bit applications. The code still carries little-endian assumptions for some offset assembly paths. The stat marshaling code must preserve exact field ordering and widths expected by old userspace.

## Test/Build Signals
Signals include successful execution of 32-bit binaries using large-file syscalls, stat family calls, mmap, and clone. Build/runtime coverage depends on `CONFIG_IA32_EMULATION`.
