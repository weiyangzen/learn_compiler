# Research: sources/llvm-project/bolt/runtime/hugify.cpp

## Purpose

`hugify.cpp` implements BOLT's runtime helper for placing hot code on transparent huge pages. It runs at program startup through a BOLT-inserted entry hook, identifies the BOLT-emitted hot text range, and either applies `MADV_HUGEPAGE` directly or uses an older-kernel remapping workaround.

## Important APIs and Data Structures

- `__bolt_hugify_self()` is the naked entry hook that saves machine state, calls the implementation, restores state, and jumps to `__bolt_hugify_start_program`.
- `__bolt_hugify_self_impl()` computes the huge-page-aligned hot range and performs the hugify operation.
- `getKernelVersion()` parses `uname()` release components into major, minor, and release fields.
- `hasPagecacheTHPSupport()` checks transparent hugepage sysfs state and kernel version support.
- `hugifyForOldKernel()` remaps the hot range to encourage huge-page backing on kernels without pagecache THP support.
- Extern symbols `__hot_start`, `__hot_end`, and `__bolt_hugify_start_program` are supplied by BOLT.

## Control Flow

The file is compiled only for x86_64 or aarch64/arm64 non-Apple targets. Startup enters `__bolt_hugify_self()`, which uses architecture `SAVE_ALL`/`RESTORE_ALL` assembly from `common.h`'s selected syscall header. The implementation aligns `__hot_start` down and `__hot_end` up to 2 MiB boundaries, then checks whether the kernel supports pagecache THP by reading `/sys/kernel/mm/transparent_hugepage/enabled` and requiring Linux 5.10 or newer.

If pagecache THP support is missing, `hugifyForOldKernel()` allocates temporary writable memory, copies hot code out, disables THP disablement with `prctl`, remaps the original hot range as anonymous writable memory, marks it `MADV_HUGEPAGE`, copies code back, restores read/execute permissions, and unmaps the temporary buffer. If support is present, it directly calls `madvise(MADV_HUGEPAGE)` on the aligned hot range.

## Dependencies

The file depends on `common.h`, architecture save/restore macros and syscall wrappers, Linux sysfs THP configuration, `uname`, `mmap`, `madvise`, `mprotect`, `munmap`, `prctl`, and BOLT-emitted hot-section symbols. It is excluded for Apple builds.

## Integration Points

BOLT emits or resolves `__hot_start`, `__hot_end`, and the startup trampoline when `--hugify` or related hot-text functionality is used. The runtime archive built by `runtime/CMakeLists.txt` supplies this helper to rewritten binaries. Its behavior is coupled to BOLT's section layout and entry-point patching.

## Risks

The helper modifies executable mappings at process startup, so address alignment, permissions, and exact hot-range bounds are critical. The old-kernel workaround temporarily maps hot text writable and depends on copying the exact code bytes back before execution resumes. Kernel-version parsing leaves fields unchanged if parsing fails, so callers depend on default stack contents only through current control flow. Failure paths terminate the process via `reportError()`, which can be severe for production binaries.

## Test and Build Signals

Build signals include compilation of `bolt_rt_hugify` on x86_64 and aarch64 Linux and exclusion on unsupported platforms. Runtime signals include successful startup continuation through `__bolt_hugify_start_program`, successful `madvise` on supported kernels, correct fallback behavior on older kernels, preserved program execution after remapping, and meaningful diagnostics when mapping or advice calls fail.
