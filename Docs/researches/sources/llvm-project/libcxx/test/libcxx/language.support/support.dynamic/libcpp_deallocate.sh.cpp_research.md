# Research: sources/llvm-project/libcxx/test/libcxx/language.support/support.dynamic/libcpp_deallocate.sh.cpp

## Purpose

This file is a lit shell-style multi-command test covering language-support library behavior. It is intentionally scoped to the local libc++ test behavior encoded in this source and its immediate test harness usage.

## Important APIs/Data Structures

Included interfaces are `cassert`, `cstdlib`, `new`, `test_macros.h`, `include/aligned_alloc.h`. Local functions include `reset`, `expect_plain`, `expect_size`, `expect_align`, `expect_size_align`, `test_libcpp_dealloc`, `test_allocator_and_new_match`, `main`. Local helper types include `alloc_stats`, `TEST_ALIGNAS`. Important macros/features referenced include `TEST_NOEXCEPT`, `TEST_ALIGNOF`, `TEST_ALIGNAS`, `TEST_STD_VER`.

## Control Flow

Lit compiles one or more translation units with mode-specific macros, links them as directed by the `RUN` lines, and runs the resulting executable when the script reaches its execution step.

## Dependencies

The file depends on direct includes `cassert`, `cstdlib`, `new`, `test_macros.h`, `include/aligned_alloc.h`; standard libc++ test macros and feature gates; explicit lit `RUN` compile/link commands.

## Integration Points

As a lit shell-style multi-command test, this source integrates with the libc++ lit suite under `language.support/support.dynamic`. It protects the implementation-facing contract for this library area rather than serving as a public header itself.

## Risks

Key risks are lit feature gates can hide regressions or produce target-specific expectations.

## Test/Build Signals

Build/test signals are 35 runtime assertions; 8 RUN lines. `RUN`: %{build} -faligned-allocation -fsized-deallocation; %{run}; %{build} -faligned-allocation -fno-sized-deallocation -DNO_SIZE; %{run} `UNSUPPORTED`: ubsan `XFAIL`: target={{.+}}-zos{{.*}}; sanitizer-new-delete && !hwasan; gcc `ADDITIONAL_COMPILE_FLAGS`: -I %{libcxx-dir}/src -Wno-macro-redefined A passing signal is the lit result matching these local assertions, diagnostics, and feature restrictions.
