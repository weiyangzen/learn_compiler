# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormatClasses.h

## Purpose
Defines common matcher and type-specifier classes shared by formatter lookup code.

## Important APIs/Data Structures
`HardcodedFormatters` defines finder callback vectors for hardcoded formats, summaries, and synthetic providers. `FormattersMatchCandidate` stores a candidate type name, script interpreter, `TypeImpl`, stripping flags, and pointer stripped depth. `FormattersMatchData` lazily computes candidate matches, cache key, languages, value object, and dynamic type mode. `TypeNameSpecifierImpl` stores exact/regex/callback formatter match specs by name or compiler type.

## Control Flow
`FormatManager` builds match data from a value object. Containers compare match candidates against registered formatter specs, then `IsMatch` applies cascade, pointer, reference, typedef, and pointer-depth rules.

## Dependencies
Uses `TypeFormat`, `TypeSummary`, `TypeSynthetic`, `ScriptInterpreter`, `CompilerType`, `Type`, `ValueObject`, and LLDB formatter enums.

## Integration Points
This is the shared contract between formatter registration commands, caches, language categories, and runtime lookup.

## Risks
Candidate ordering and stripping flags directly affect which formatter applies. Callback matching requires a valid script interpreter and type object.

## Test/Build Signals
Tests should cover typedef/pointer/reference stripping, pointer match depth, exact versus regex versus callback specifiers, and candidate language/cache-key generation.
