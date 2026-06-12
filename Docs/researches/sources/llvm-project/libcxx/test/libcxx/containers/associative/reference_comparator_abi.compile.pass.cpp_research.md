# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/reference_comparator_abi.compile.pass.cpp

## Purpose
Pins associative container layout when the comparator type is a reference, guarding against an unintended ABI change from the compressed-pair implementation.

## Important APIs/Data Structures
Defines aligned comparator `Cmp`, wrapper structs containing a leading `char` and one set/multiset/map/multimap, and compares reference-comparator layouts to function-pointer comparator layouts.

## Control Flow
All behavior is in `static_assert`s comparing `sizeof` for each wrapper specialization.

## Dependencies
Includes `<set>`, `<map>`, and `test_macros.h`.

## Integration Points
Covers an ABI edge case for ordered containers with comparator reference types, even though comments note such comparators may be questionable.

## Risks
If reference comparators are later made ill-formed, this test would become obsolete. It also includes a typo-like doubled `https://` in a comment but no functional impact.

## Test/Build Signals
Compile-only `sizeof` equality assertions are the signal.
