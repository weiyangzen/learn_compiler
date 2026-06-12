# Research: sources/llvm-project/flang/include/flang/Evaluate/target.h

## Purpose
This header defines the target architecture characteristics required by semantic analysis and constant evaluation: type sizes/alignments, endianness, IEEE feature support, rounding mode, pointer sizes, and selected-kind logic.

## Important APIs/data structures
`IeeeFeature` enumerates IEEE capabilities and `IeeeFeatures` stores them as an enum set. `TargetCharacteristics` exposes target flags, subnormal flushing controls, subnormal exception support, rounding mode, type enable/disable and byte-size/alignment queries, selected integer/logical/real kind selection, compiler option/version strings, architecture/OS flags, and pointer integer kind.

Static `defaultRounding` supplies the default arithmetic rounding used by real and complex evaluation.

## Control flow
The object starts with defaults from its constructor, then clients mutate settings for a target. Type-kind queries use internal category/kind arrays. Selected-kind APIs search enabled kinds for requested precision/range/bit requirements.

## Dependencies
The header depends on common enum utilities, target rounding, type-kind limits, `common.h`, Fortran support, and fixed-width integers.

## Integration points
`FoldingContext` stores a `TargetCharacteristics` reference. `Real<>`, `Complex<>`, type size measurement, DATA initialization, and semantic kind selection all rely on this target model.

## Risks
Incorrect enabled type sizes or alignments can corrupt constant initialization and selected-kind results. Global `defaultRounding` is shared state. Subnormal flushing and IEEE feature flags must match both compile-time assumptions and runtime target behavior.

## Test/build signals
Tests should cover enabling/disabling kinds, byte size/alignment lookup, selected kind results, big-endian toggling, subnormal control per kind and aggregate, rounding mode updates, compiler string storage, and PPC/SPARC/Windows flags.
