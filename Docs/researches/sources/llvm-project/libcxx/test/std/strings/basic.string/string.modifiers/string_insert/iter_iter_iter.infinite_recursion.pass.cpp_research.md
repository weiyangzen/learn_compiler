# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_insert/iter_iter_iter.infinite_recursion.pass.cpp

## Purpose
This libc++ conformance test covers `std::basic_string` insert scenario `iter_iter_iter.infinite_recursion`.

## Important APIs/Data Structures
Important APIs and data structures include the insert overload named by the test and content/invariant checks. The helper code checks returned iterators, resulting content, size/capacity, libc++ invariants, allocator variants, and ASan annotation state where present. The source comment identifies the exercised declaration as: `Make sure basic_string::insert does not cause infinite recursion.`.

## Control Flow
The file inserts into empty, short, and long strings at beginning, middle, and end positions using representative sources. Exception branches, when present, verify that failed insertion leaves the original string and iterators intact.

## Dependencies
The file depends on `<algorithm>`, `<cassert>`, `<string>`, `"test_macros.h"`, `"asan_testing.h"`. These provide `std::basic_string`, assertions, allocator/iterator fixtures, feature-test macros, and any operation-specific helpers used directly by this test.

## Integration Points
This file is part of the string modifier suite, validating mutation APIs that share storage growth, iterator invalidation, allocator, exception-safety, and ASan annotation responsibilities in libc++.

## Risks
Insert paths are risky around reallocation, iterator invalidation, overlapping/self insertion, single-pass iterators, exception rollback, and return iterator positioning.

## Test/Build Signals
Build/test signals include ASan string annotation checks. Runtime success is indicated by all `assert` checks passing under the libc++ test runner.
