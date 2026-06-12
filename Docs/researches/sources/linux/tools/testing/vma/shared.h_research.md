# Research: sources/linux/tools/testing/vma/shared.h

## Purpose
Declares the VMA userspace test harness API and assertion helpers.

## Important APIs/Data Structures
Includes shared compatibility headers and kernel VMA headers, defines assertion macros `TEST`, `ASSERT_TRUE`, `ASSERT_FALSE`, `ASSERT_EQ`, `ASSERT_NE`, flag comparison macros, declares VMA allocation/link/cleanup helpers, and provides `dummy_close()`.

## Control Flow
VMA tests include this header to create test cases, assert conditions, allocate VMAs, and call into the included kernel VMA implementation through a consistent harness API.

## Dependencies
Depends on generated bit-length headers, maple shared support, `vma_internal.h`, kernel `mm/vma.h`, and local stubs/duplicates.

## Integration Points
Primary contract between VMA test source files, `shared.c`, and `main.c`.

## Risks
Assertion macros abort immediately and may limit multi-failure diagnostics; declarations must track helper implementations and kernel VMA API changes.

## Test/Build Signals
Compile-time consistency and clear assertion failures during VMA test runs are the main signals.
