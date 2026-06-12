# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_ostream/inserters_character/wchar_t/deleted.cc

## Purpose
- Checks formatted insertion overloads for characters and character strings, including deleted or
  ambiguity-prone overload sets. Targets overloads intentionally defined as deleted. This is a
  compile-only test, so success is defined by accepted or rejected compilation rather than runtime
  output.

## Important APIs/Data Structures
- Exercises character and character-string insertion overloads, including overload resolution and
  deleted candidates.

## Control Flow
- Defines helper test routines: `test_character_inserters()`, `test_string_inserters()`.

## Dependencies
- Includes: `<ostream>`.

## Integration Points
- Anchored to standard wording or issue references noted in comments: `29.7.2 Header <ostream>
  synopsys; deleted character inserters.`.

## Risks
- Diagnostic text or overload-selection expectations can be brittle across compiler front-end wording
  changes even when semantics are unchanged.
- Wide-character coverage depends on the wide-stream code path staying behaviorally aligned with the
  `char` specialization.
- Character inserter tests are sensitive to overload sets, promotions, and deleted-function
  participation during standard evolution.

## Test/Build Signals
- Dejagnu directive: `{ dg-do compile { target c++20 }`.
- Dejagnu directive: `{ dg-skip-if "" { *-*-* }`.
