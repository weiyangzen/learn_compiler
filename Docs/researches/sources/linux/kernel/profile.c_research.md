# Research: sources/linux/kernel/profile.c

## Purpose

`profile.c` implements legacy kernel profiling support using a direct-mapped counter buffer over kernel text, boot-time mode selection, profile hit accounting, and optional `/proc/profile` binary access/reset.

## Important APIs and Data Structures

- `prof_on` selects profiling mode and is exported GPL-only.
- `prof_buffer`, `prof_len`, and `prof_shift` describe the atomic hit-count array and resolution.
- `profile_setup()` parses the `profile=` boot parameter.
- `profile_init()` allocates the counter buffer.
- `profile_hits()` and `profile_tick()` record profile events.
- `read_profile()` and `write_profile()` implement `/proc/profile`.
- `setup_profiling_timer()` is a weak architecture hook for changing profiling interrupt frequency.

## Control Flow

Boot parsing accepts numeric CPU profiling shifts or named modes such as `schedule` and `kvm`, optionally with a shift after a comma. Initialization computes the number of buckets from `_stext.._etext`, allocates zeroed counters with `kzalloc()`, `alloc_pages_exact()`, or `vzalloc()`, and disables profiling if the shift makes the buffer empty.

When profiling is active, `profile_hits()` checks the requested type and updates the bucket for a kernel PC. `profile_tick()` samples interrupt registers, ignores user mode, and records the architecture's `profile_pc()`. With procfs, reading returns the sample step followed by raw counter data, and writing clears counters and may update a profiling timer multiplier on SMP.

## Dependencies

The file depends on kernel text section symbols, architecture `profile_pc()` and IRQ register access, atomic counters, memory allocation, procfs, uaccess helpers, scheduler/stat headers, and optional SMP timer setup.

## Integration Points

The boot command line `profile=` enables the feature. Other kernel code can call exported `profile_hits()`. Procfs creates `/proc/profile` at `subsys_initcall` time when profiling is active. Architecture code may override `setup_profiling_timer()`.

## Risks

This is legacy low-level profiling and exposes raw binary data whose layout depends on `atomic_t` size and `prof_shift`. The `/proc/profile` read path assumes `prof_buffer` exists when proc entry exists. Oversized shifts disable profiling; large text sizes can force vmalloc fallback. Timer multiplier changes are architecture-dependent and can return `-EINVAL`.

## Test and Build Signals

Build signals include `CONFIG_PROC_FS` for proc access and architecture support for profiling hooks. Runtime signals include boot logs announcing profiling mode/shift, nonzero counters after kernel execution, `/proc/profile` size of `(1 + prof_len) * sizeof(atomic_t)`, successful counter reset on write, and no user-mode samples from `profile_tick()`.
