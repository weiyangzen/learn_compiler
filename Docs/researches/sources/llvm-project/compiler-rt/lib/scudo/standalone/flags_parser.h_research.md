# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/flags_parser.h

## Purpose
`flags_parser.h` declares the parser interface and storage used to parse Scudo runtime flags.

## Important APIs/data structures
`FlagType` has `FT_bool` and `FT_int`. `FlagParser` stores up to `MaxFlags = 20` `Flag` entries with name, description, type, and variable pointer. Public APIs are `registerFlag`, `parseString`, `parseStringPair`, and `printFlagDescriptions`. `reportUnrecognizedFlags()` is declared for delayed warning emission.

## Control flow
Clients register flag metadata, then parse one or more strings or individual name/value pairs. The parser maintains `Buffer` and `Pos` while scanning input.

## Dependencies
It includes `report.h`, `string_utils.h`, and standard `stddef.h`.

## Integration points
`flags.cpp` is the main user. The `Flags` structure generated from `flags.inc` supplies variable addresses registered here.

## Risks
`MaxFlags` must remain large enough for all Scudo and optional GWP-ASan flags. Variable pointers are untyped `void *`, so type mismatches are only prevented by consistent macro expansion.

## Test/build signals
Compilation catches missing type enum cases when new flag types are added. Parser tests should check maximum registration count and public parsing behavior.
