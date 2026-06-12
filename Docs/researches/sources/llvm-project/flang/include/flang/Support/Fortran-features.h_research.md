# Research: sources/llvm-project/flang/include/flang/Support/Fortran-features.h

## Purpose
Defines feature and warning controls for standard, nonstandard, extension, portability, and suspicious-usage behavior accepted or diagnosed by Flang.

## Important APIs/Data Structures
`LanguageFeature` enumerates many extensions and compatibility modes, including OpenACC/OpenMP/CUDA, DEC/Cray features, coarrays, unsigned, and relaxed checks. `UsageWarning` enumerates portability and suspicious-usage warnings. `LanguageFeatureControl` tracks disabled features, warning selections, all-warning modes, CLI spellings, deprecated spellings, and operator-name spellings.

## Control Flow
Callers enable/disable features and warnings, query `IsEnabled` or `ShouldWarn`, and parse warning option strings through `FindWarning`/`EnableWarning`. The class maintains maps from CLI spellings to enum variants and canonical/deprecated spellings.

## Dependencies
Depends on `Fortran.h`, `flang/Common/enum-set.h`, and standard containers. It uses operators/types from `Fortran::common`.

## Integration Points
`SemanticsContext` stores a `LanguageFeatureControl` and semantic diagnostics query it for extension acceptance and warning emission. Frontend option processing also maps user flags into this control object.

## Risks
The large enum lists are specification and compatibility-policy hot spots. CLI spelling maps must stay synchronized with enum values. Disabling warnings globally can mask intended diagnostics.

## Test/Build Signals
Tests should cover enabling/disabling extensions, `-W` spelling recognition, deprecated warning spelling, all/nonstandard warning modes, and diagnostics gated by language features.
