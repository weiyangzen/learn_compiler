# Research: sources/llvm-project/libcxx/test/support/is_transparent.h

## Purpose
Defines comparator and comparable-value fixtures for testing transparent lookup support in associative containers and comparison utilities. The file is active only after C++11.

## Important APIs/Data Structures
The main fixtures are `transparent_less`, `transparent_less_not_referenceable`, `transparent_less_nonempty`, `transparent_less_no_type`, `transparent_less_private`, `transparent_less_not_a_type`, and `C2Int`. The `is_transparent` member is intentionally present, absent, private, non-referenceable, or non-type depending on the case.

## Control Flow
The comparator call operators perfectly forward two operands to `<`. `C2Int` supplies conversion-like comparison coverage through free `operator<` overloads with `int` and `C2Int`.

## Dependencies
Depends on `test_macros.h` and `<functional>`; it also uses forwarding utilities made available through the included test support environment.

## Integration Points
Used by container tests that need to distinguish valid transparent comparators from malformed comparator types and verify heterogeneous lookup.

## Risks
The nonempty transparent comparator guards against implementation assumptions about empty-base optimization. Private or non-type `is_transparent` members can expose incorrect SFINAE detection.

## Test/Build Signals
Build success under C++14 and later confirms the fixtures remain usable; downstream tests provide the behavioral assertions.
