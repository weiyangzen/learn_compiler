# Research: sources/linux/tools/sched_ext/include/scx/common.h

## Purpose
This is the central userspace sched_ext support header. It provides basic integer typedefs, fatal error macros, resizable BPF data-section support, and includes the userspace compatibility, enum, exit-info, and arena helper layers.

## Important APIs/Data Structures
It defines fixed-width aliases `u8/u16/u32/u64` and signed variants. `SCX_BUG()` and `SCX_BUG_ON()` print source location and optional `errno` information before exiting. `RESIZE_ARRAY()` resizes a skeleton data-section map and refreshes the skeleton pointer for arrays declared with BPF-side `RESIZABLE_ARRAY()`.

## Control Flow
The header has no independent runtime flow. The most important runtime action occurs when userspace loaders call `RESIZE_ARRAY()` before loading a BPF skeleton, changing map value size and skeleton initial-value pointers.

## Dependencies
It depends on libc headers, errno handling, libbpf map APIs used by `RESIZE_ARRAY()`, and generated/adjacent sched_ext headers.

## Integration Points
All userspace scheduler loaders include this file. It ties BPF skeleton code to compatibility loading (`SCX_OPS_OPEN/LOAD/ATTACH`), enum initialization, user-exit reporting, and shared arena no-op definitions.

## Risks
`SCX_BUG()` exits immediately, so callers must not use it for recoverable conditions. `RESIZE_ARRAY()` assumes the target skeleton map and generated section pointer follow libbpf naming conventions.

## Test/Build Signals
Userspace scheduler compilation validates typedef and include compatibility. Runtime load failures from `SCX_BUG_ON()` produce explicit stderr diagnostics with file and line context.
