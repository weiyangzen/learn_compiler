# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnintendedCharOstreamOutputCheck.h

## Purpose
Declares the check for accidental character output of numeric char types.

## Important APIs/data structures
Stores `AllowedTypes` and optional `CastTypeName`, gates on C++, and overrides option storage, matcher registration, and diagnostics.

## Control flow
Construction loads list and optional cast target used by the implementation's matcher exclusions and fix-it generation.

## Dependencies
Depends on clang-tidy base APIs and `<optional>`.

## Integration points
Included by the implementation; registration is elsewhere.

## Risks
Option parsing and serialization must preserve semicolon-separated type names and absent/present optional cast names.

## Test/build signals
Compile checks validate optional state; tests should inspect fix-it text and option round-tripping.

## Additional scope note
The two private fields show the check has both suppression policy and fix-it policy: `AllowedTypes` controls whether a diagnostic is produced, while `CastTypeName` controls generated replacement text.
