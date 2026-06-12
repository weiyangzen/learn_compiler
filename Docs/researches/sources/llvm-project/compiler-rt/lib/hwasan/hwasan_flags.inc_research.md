# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_flags.inc

## Purpose
This include file is the single list of HWASan-specific runtime flags. It is expanded by `hwasan_flags.h` to define fields and by `hwasan.cpp` to set defaults and register parser metadata.

## Important APIs/Data Structures
The file requires `HWASAN_FLAG(Type, Name, DefaultValue, Description)`. Flags cover thread verbosity, malloc/free tagging, stats, halt behavior, live-thread report printing, allocator tagging disabling, random tags, fill sizes/bytes, heap and stack history sizes, Android memory stats export, malloc bisection, syscall ABI failure behavior, fixed shadow base, and tag bit restriction.

## Control Flow
There is no direct control flow. The X-macro entries are consumed by callers that define `HWASAN_FLAG` differently.

## Dependencies
It depends on consumers defining `HWASAN_FLAG` before inclusion. Type names such as `bool`, `int`, and `uptr` must be valid in the including context.

## Integration Points
Allocator code reads tag, fill, bisection, and history flags. Platform code reads `fail_without_syscall_abi` and `fixed_shadow_base`. Reporting uses `halt_on_error`, `print_live_threads_info`, and history sizes.

## Risks
Defaults directly affect sanitizer behavior and test expectations. Bisection and tag-bit options can reduce detection coverage. `fixed_shadow_base` must coordinate with compiler mapping options and address-space availability.

## Test/Build Signals
Parser registration and `HWASAN_OPTIONS` tests are the primary signals. Runtime allocation, reporting, and platform ABI tests also reflect these defaults.
