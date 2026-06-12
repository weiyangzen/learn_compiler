# Research: sources/linux/arch/arm64/kernel/vdso32/vgettimeofday.c

## Purpose
- Exposes compat 32-bit vDSO time entry points for AArch32 userspace on arm64.
- Adapts both 32-bit and 64-bit timespec ABI variants onto shared common vDSO helpers.

## Important APIs/Data Structures
- Exports `__vdso_clock_gettime`, `__vdso_clock_gettime64`, `__vdso_gettimeofday`, `__vdso_clock_getres`, and `__vdso_clock_getres_time64`.
- Defines dummy `__aeabi_unwind_cpp_pr{0,1,2}` to satisfy compiler-emitted references.

## Control Flow
- Each exported time function forwards directly to the appropriate common helper (`__cvdso_clock_gettime32`, `__cvdso_clock_gettime`, `__cvdso_gettimeofday`, `__cvdso_clock_getres_time32`, `__cvdso_clock_getres`).
- The unwind stub functions are empty placeholders only.

## Dependencies
- Depends on shared vDSO gettime headers and compat ABI types.

## Integration Points
- Mapped into AArch32 processes as part of the compat vDSO.
- The empty `__aeabi_unwind_cpp_pr*` functions prevent unresolved references from the 32-bit compiler/runtime model.

## Risks
- ABI surface spans both old 32-bit time and time64 entry points, so symbol/export drift has userspace impact.
- The unwind stubs are intentionally minimal; removing them may break linking even though runtime logic does not use them directly.

## Test/Build Signals
- `#define BUILD_VDSO32_64` is an explicit configuration signal for shared header behavior.
- The file’s mixed 32-bit/time64 wrappers indicate ongoing compat ABI coexistence.
