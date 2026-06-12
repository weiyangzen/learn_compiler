# Research: sources/llvm-project/flang/include/flang/Parser/message.h

## Purpose
Defines Flang parser diagnostic message types, severities, formatting helpers, nested context attachments, message collections, and scoped contextual emission utilities.

## Important APIs/Data Structures
- `Severity` classifies diagnostics as fatal errors, warnings, portability notes, explanatory attachments, context attachments, TODO fatal errors, or neutral text.
- `MessageFixedText` stores static text plus severity and is produced by user-defined literals such as `_err_en_US`, `_warn_en_US`, `_port_en_US`, and `_todo_en_US`.
- `MessageFormattedText` formats `MessageFixedText` with printf-style arguments while preserving severity and owning converted string arguments.
- `MessageExpectedText` represents parser "expected ..." text and supports merging expected tokens or character sets.
- `Message` is a reference-counted diagnostic with a `ProvenanceRange` or `CharBlock` location, fixed/formatted/expected text, optional language-feature or usage-warning metadata, and attachment links.
- `Messages` owns a list of `Message` objects and provides emission, merge, annex, copy, provenance resolution, warning filtering, and fatal-error checks.
- `ContextualMessages` wraps a current location, message buffer, and context message with scoped restorers for temporary redirection or suppression.

## Control Flow
- Parser and semantic code create diagnostics through `Messages::Say()` or `ContextualMessages::Say()`.
- Warning helpers check module-file status and `LanguageFeatureControl` before materializing a warning.
- Attachments are linked from `Message` objects and can be marked as context, explanation, or neutral information depending on severity.
- `ResolveProvenances()` converts `CharBlock` locations into provenance ranges before final emission.
- `Emit()` renders sorted diagnostics using `AllCookedSources`, optionally echoing source lines, applying feature hints, limiting errors, or treating warnings as errors.

## Dependencies
- Depends on parser source-location types (`char-block.h`, `char-set.h`, `provenance.h`) and Flang common utilities for reference counting, restorers, idioms, and feature controls.
- Uses standard containers and variants for message storage, conversion lifetimes, and location/text alternatives.
- Emits through LLVM raw streams via declarations implemented outside this header.

## Integration Points
- `ParseState` embeds `Messages` and uses `Message::Reference` for nested parse context.
- Parser combinators use `MessageExpectedText` to merge failed-parse expectations.
- Diagnostics produced for language features and usage warnings integrate with `Fortran-features.h` controls.
- `instrumented-parser.h` stores and restores `Messages` while logging parser behavior.

## Risks
- `MessageFormattedText` relies on printf-style formatting; mismatched format specifiers and arguments can create runtime formatting issues.
- Some locations start as `CharBlock`; callers must resolve provenances before user-facing emission when source mapping is required.
- Reference-counted attachments and context chains require care to avoid incorrect sharing or stale context.
- Warning filtering depends on both module-file status and feature-control state, so tests must cover disabled, enabled, and warning-as-error modes.

## Test/Build Signals
- Build signals include successful literal operators, variadic formatting, reference-counted attachment operations, and LLVM stream emission declarations.
- Tests should cover severity classification, expected-text merging, message ordering, context attachment rendering, provenance resolution, warning suppression, warning escalation, and max-error limiting.
- Parser failure tests should confirm mergeable expected diagnostics combine rather than duplicate.
