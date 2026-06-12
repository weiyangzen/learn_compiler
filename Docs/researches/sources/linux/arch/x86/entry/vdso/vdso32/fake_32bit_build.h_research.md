# Research: sources/linux/arch/x86/entry/vdso/vdso32/fake_32bit_build.h

## Purpose
Fakes enough 32-bit kernel configuration symbols to let the 32-bit vDSO sources compile correctly when they are built from an x86-64 kernel tree.

## Important APIs/Data Structures
The file undefines 64-bit-oriented config symbols and redefines a small 32-bit subset such as `CONFIG_X86_32`, `CONFIG_PGTABLE_LEVELS 2`, `CONFIG_PAGE_OFFSET 0`, and `CONFIG_NR_CPUS 1`. It also defines `BUILD_VDSO32_64` so shared sources can distinguish this hybrid build case.

## Control Flow
There is no runtime logic. Preprocessor overrides rewrite configuration assumptions before the compiler sees shared headers and sources.

## Dependencies
Consumed only when `vdso32/Makefile` detects `CONFIG_X86_64` and forces inclusion with `-include`. Shared sources like `common/vclock_gettime.c` use `BUILD_VDSO32_64` to choose ABI-specific symbol sets.

## Integration Points
This file is a narrow build-time compatibility shim between the 64-bit kernel configuration environment and the 32-bit user ABI of the compat vDSO.

## Risks
If the fake config set falls behind what the shared headers expect, the 32-bit vDSO can compile with subtly wrong assumptions about layout, page tables, or feature macros. Because the shim intentionally lies to the preprocessor, it needs periodic maintenance when shared code changes.

## Test/Build Signals
Signals are successful 32-bit vDSO compilation on x86-64 trees and correct conditional compilation of shared sources that test `BUILD_VDSO32_64`. Failures usually appear as compile-time type/layout mismatches rather than runtime-only bugs.
