# Research: sources/llvm-project/libcxx/test/libcxx-03/language.support/support.dynamic/libcpp_deallocate.sh.cpp

## Purpose
This file shell-lit test for libc++ aligned and sized deallocation overloads under `-faligned-allocation` and `-fsized-deallocation`, including allocator/new matching. It belongs to the language-support ABI/runtime behavior portion of the requested subset.

Source intent cues:
- Test libc++'s implementation of align_val_t, and the relevant new/delete
- overloads in all dialects when -faligned-allocation is present.
- Libc++ when built for z/OS doesn't contain the aligned allocation functions,
- nor does the dynamic library shipped with z/OS.
- TODO: Investigate this failure
- GCC doesn't support the aligned-allocation flags.

## Important APIs/Data Structures
- standard API references: `std::size_t`, `std::align_val_t`, `std::__libcpp_aligned_free`, `std::max_align_t`, `std::__libcpp_deallocate_unsized`, `std::__libcpp_deallocate`.
- libc++ internal names: `__cxx03`, `__memory`, `__libcpp_aligned_free`, `__STDCPP_DEFAULT_NEW_ALIGNMENT__`, `__libcpp_deallocate_unsized`, `__libcpp_deallocate`.
- local test types/classes: `alloc_stats`, `TEST_ALIGNAS`.
- local functions/helpers: `TEST_CLANG_DIAGNOSTIC_IGNORED`, `alloc_stats`, `reset`, `expect_plain`, `assert`, `expect_size`, `expect_align`, `expect_size_align`, `delete`, `test_libcpp_dealloc`, `TEST_ALIGNAS`, `AlignedType`.

Observed includes:
- `cassert`
- `cstdlib`
- `new`
- `test_macros.h`
- `__cxx03/__memory/aligned_alloc.h`

## Control Flow
Lit executes the explicit RUN pipeline, often compiling the same source under different macros or exception settings, then links/runs the produced executable to check cross-translation-unit behavior.

## Dependencies
Included headers/local helpers: `cassert`, `cstdlib`, `new`, `test_macros.h`, `__cxx03/__memory/aligned_alloc.h`.
Lit directives and feature gates: `// XFAIL: target={{.+}}-zos{{.*}}` `// XFAIL: sanitizer-new-delete && !hwasan` `// UNSUPPORTED: ubsan` `// XFAIL: gcc` `// RUN: %{build} -faligned-allocation -fsized-deallocation` `// RUN: %{run}` `// RUN: %{build} -faligned-allocation -fno-sized-deallocation -DNO_SIZE` `// RUN: %{run}`.

## Integration Points
Integrates with the libc++ lit suite for language-support ABI/runtime behavior; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.

## Test/Build Signals
This is a shell-lit test: success depends on the scripted compile/link/run commands completing as written. Assertion/static assertion count observed in the source: `34`.

Lit/source directives:
- // XFAIL: target={{.+}}-zos{{.*}}
- // XFAIL: sanitizer-new-delete && !hwasan
- // UNSUPPORTED: ubsan
- // XFAIL: gcc
- // RUN: %{build} -faligned-allocation -fsized-deallocation
- // RUN: %{run}
- // RUN: %{build} -faligned-allocation -fno-sized-deallocation -DNO_SIZE
- // RUN: %{run}
- // RUN: %{build} -fno-aligned-allocation -fsized-deallocation -DNO_ALIGN
- // RUN: %{run}
- // RUN: %{build} -fno-aligned-allocation -fno-sized-deallocation -DNO_ALIGN -DNO_SIZE
- // RUN: %{run}
