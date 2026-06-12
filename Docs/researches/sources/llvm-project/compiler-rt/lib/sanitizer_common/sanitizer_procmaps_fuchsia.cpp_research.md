# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_procmaps_fuchsia.cpp

## Purpose
Implements process map iteration on Fuchsia using Zircon process-self object information rather than `/proc` or Mach APIs.

## Important APIs/Data Structures
- `MemoryMappingLayout::Reset` queries `ZX_INFO_PROCESS_MAPS` into `data_.data`.
- `MemoryMappingLayout::Next` translates `zx_info_maps_t` mapping entries.
- `Error` reports an empty collected map vector.

## Control Flow
Reset clears the vector, asks Zircon for the required entry count, resizes storage, and retries until the filled count is not less than the reported count. `Next` skips non-mapping entries and copies base, size, VMO offset, MMU permissions, and mapping name to the segment.

## Dependencies
Depends on Zircon syscalls `_zx_object_get_info`, `_zx_process_self`, `zx_info_maps_t`, and `ZX_VM_PERM_*` flags, plus sanitizer vector/common helpers.

## Integration Points
Provides the Fuchsia `MemoryMappingLayout` backend used by sanitizer module discovery and symbolization. The cache flag is ignored because process-self map info is always expected to be available.

## Risks
`Error` treats an empty map vector as failure, which could conflate a syscall failure with a genuinely empty result. The reset loop relies on Zircon count semantics and clears all data on any non-OK status. Names are limited to Zircon entry name size or caller buffer size.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Fuchsia-specific runtime tests should verify mapping-name truncation, permission translation, and behavior when `_zx_object_get_info` reports growth between calls.
