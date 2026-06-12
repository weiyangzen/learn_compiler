# Research: sources/llvm-project/libcxx/src/experimental/include/tzdb/types_private.h

## Purpose
Defines private data records used to parse and evaluate IANA TZDB rules.

## Important APIs/Data Structures
Structures include `__constrained_weekday`, `__at`, `__save`, `__rule`, `__continuation`, plus variants for on/rules/save state and `__rules_storage_type`.

## Control Flow
Parser code populates rules and continuations from tzdata lines; time-zone evaluation code interprets these records to compute transition boundaries and daylight-saving offsets.

## Dependencies
Depends on chrono calendar types, string, utility, variant, and vector. Direct includes observed in the file include `chrono`, `string`, `utility`, `variant`, `vector`. Notable gates/macros include `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_HIDE_FROM_ABI`, `_LIBCPP_SRC_INCLUDE_TZDB_TYPES_PRIVATE_H`.

## Integration Points
Common private contract between `tzdb.cpp`, `time_zone.cpp`, `time_zone_private.h`, and `tzdb_list_private.h`.

## Risks
Variant alternatives and clock/save semantics must match tzdata grammar; structural changes ripple across parser and evaluator.

## Test/Build Signals
TZDB parser tests and time-zone transition tests validate these records.
