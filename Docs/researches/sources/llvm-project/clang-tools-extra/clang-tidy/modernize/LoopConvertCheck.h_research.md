# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/LoopConvertCheck.h

## Purpose
Declares the range-for conversion clang-tidy check and its high-level conversion helpers.

## Important APIs/data structures
`LoopConvertCheck` derives from `ClangTidyCheck` and declares `RangeDescriptor`, which carries container dereference needs, element type, copy/reference hints, range text, and reverse-call needs. Private state includes `TUTrackingInfo`, `MaxCopySize`, `MinConfidence`, `NamingStyle`, `IncludeInserter`, reverse-range options, and custom reverse function/header strings.

## Control flow
The implementation registers preprocessor include handling, matches candidate loops, determines convertibility, computes range descriptors, and emits fix-its through `doConversion`.

## Dependencies
Depends on `ClangTidyCheck`, `IncludeInserter`, and `LoopConvertUtils.h`.

## Integration points
Options persisted by `storeOptions` control behavior across clang-tidy configuration. Reverse range support integrates with either `std::views::reverse` or a user-provided function.

## Risks
The check stores translation-unit tracking state to avoid name conflicts and repeated modifications; reset behavior differs when diagnostics are self-contained.

## Test/build signals
Header build validates helper type visibility and option type availability. Tests should verify option serialization and custom reverse-range configuration.
