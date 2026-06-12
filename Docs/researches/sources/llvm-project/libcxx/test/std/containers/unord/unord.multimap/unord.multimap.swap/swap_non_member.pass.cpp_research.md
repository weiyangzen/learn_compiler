# Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.multimap/unord.multimap.swap/swap_non_member.pass.cpp

## Purpose
Runtime coverage for non-member `swap` on std::unordered_multimap, including populated/empty combinations and allocator/functor state.

## Important APIs/Data Structures
Important APIs/data structures: `<unordered_map> template <class Key, class T, class Hash = hash<Key>, class Pred = equal_to<Key>, class Alloc = allocator<pair<const Key, T>>> class unordered_multimap void swap(unordered_multimap& __u);`. The test uses custom `Hash`, `Compare`, `test_allocator`/`other_allocator`/`min_allocator`, duplicate values, and content checks.

## Control Flow
Control flow: multiple pairs of containers are built with different contents and policy states, swapped via unqualified/non-member `swap`, then inspected for exchanged sizes, bucket metadata, hash/equality/allocator state, and duplicate-key contents.

## Dependencies
The file depends on <unordered_map>, C assert/type-trait support as used by the assertions, libc++ test macros, and local test utilities named by its includes: <unordered_map>, <string>, <set>, <cassert>, <cstddef>, <iterator>, "test_macros.h", "../../../check_consecutive.h", "../../../test_compare.h", "../../../test_hash.h", "test_allocator.h", "min_allocator.h".

## Integration Points
Integration points: Non-member swap forwards to container swap and participates in ADL used by generic code.

## Risks
Risks: Swap must exchange node tables and policy state consistently while respecting allocator propagation rules. Empty/populated swaps can expose bucket ownership bugs.

## Test/Build Signals
Test/build signals: This is a libc++ lit runtime test. Relevant annotations are: No lit feature gate is declared in the file. Successful signals are compilation under the intended language modes and runtime assertions confirming both containers receive the other side's contents and metadata after swap.
