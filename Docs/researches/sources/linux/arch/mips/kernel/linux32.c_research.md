# Research: sources/linux/arch/mips/kernel/linux32.c

## Purpose
This file provides MIPS compat syscall wrappers that translate 32-bit ABI argument layouts into the native kernel interfaces, primarily for 64-bit kernels supporting O32 processes.

## Important APIs/Data Structures
- `merge_64(r1, r2)` reconstructs a 64-bit value from ABI-split register pairs with endianness-aware ordering.
- Wrapper entry points include `sys32_truncate64`, `sys32_ftruncate64`, `sys32_llseek`, `sys32_readahead`, `sys32_sync_file_range`, `sys32_fadvise64_64`, and `sys32_fallocate`.
- `sys32_personality` preserves `PER_LINUX32` semantics when userspace asks for the native `PER_LINUX` personality.

## Control Flow
- Most wrappers simply merge 32-bit halves and delegate to the corresponding `ksys_*` or `sys_*` implementation.
- `sys32_personality()` adjusts incoming and outgoing personality values so compat processes retain the 32-bit Linux personality model.
- No local state is retained; these are pure argument-adaptation entry points.

## Dependencies
- Relies on the generic syscall implementations declared in `<linux/syscalls.h>` and `<asm/syscalls.h>`.
- Pulls in many compat-relevant kernel headers because the file historically houses broader compat definitions, though this subset only uses a small portion directly.

## Integration Points
- Connected to the compat syscall tables referenced by MIPS ABI-specific entry code.
- The wrappers form part of the user/kernel ABI surface for 32-bit applications on wider kernels.

## Risks
- Argument packing is endian-sensitive; a broken `merge_64` would silently corrupt offsets and lengths across many syscalls.
- Personality translation is ABI-visible and can affect userspace feature detection and signal behavior.

## Test/Build Signals
- Runtime validation comes from compat userspace successfully performing large-file operations, `pread/pwrite`, `llseek`, `fallocate`, and personality transitions.
- Build coverage depends on compat ABI configurations such as O32-on-64-bit support.
