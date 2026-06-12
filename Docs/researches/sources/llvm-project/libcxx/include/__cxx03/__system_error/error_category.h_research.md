# Research: sources/llvm-project/libcxx/include/__cxx03/__system_error/error_category.h

## Purpose
Declares the base `std::error_category` interface and category accessor functions for libc++ system error support.

## Important APIs/Data Structures
Declares `class error_category` with name, message, `default_error_condition`, `equivalent` overloads, comparison operators, and deleted copy/assignment. Declares `generic_category()` and `system_category()`. Also declares hidden helper `__do_message` for message generation.

## Control Flow
Most behavior is virtual and implemented out of line. Inline comparisons compare category object addresses, establishing category identity by singleton address. Ordering also uses address comparison for associative containers.

## Dependencies
Includes `__config` and `string`; forward declares `error_code` and `error_condition`.

## Integration Points
This is the root polymorphic interface for `error_code`, `error_condition`, and `system_error`. Category singleton functions bridge portable generic errors and platform system errors.

## Risks
Address identity is fundamental; category singletons must have stable storage and ABI. Virtual function layout and exported symbols are ABI-sensitive. Message generation must remain available in the compiled library.

## Test/Build Signals
ABI and runtime tests should check category singleton identity, virtual dispatch through generic/system categories, equivalence behavior with error_code/error_condition, and message strings where platform-stable.
