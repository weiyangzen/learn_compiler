# Research: sources/llvm-project/flang/lib/Parser/message.cpp

## Purpose
This file implements parser diagnostic text formatting, provenance resolution, message merging, attachment chains, sorting, and emission.

## Important APIs/data structures
- `MessageFixedText::endOfFileMessage` is the canonical EOF diagnostic text emitted by `nextCh`.
- `MessageFormattedText::Format()` formats printf-style localized text and owns converted strings.
- `MessageExpectedText::ToString()` and `Merge()` format and combine expected-token diagnostics.
- `Message` manages severity, language-feature hints, source location, attachments, context attachments, provenance resolution, equality, and emission.
- `Messages` is a collection that merges, copies, sorts, emits, attaches, and checks fatality of multiple messages.

## Control flow
Formatted messages convert fixed text to a NUL-terminated string when needed, compute formatted size, allocate a buffer, and store the result. Expected-token messages format either literal blocks or `SetOfChars`, with special newline handling. Message emission resolves a `ProvenanceRange`, prefixes by severity, emits source context, then walks attachment chains while truncating repetitive context attachments. `Messages::Emit()` stable-sorts messages, suppresses duplicates at the same location, emits until an optional error limit, and counts warnings as errors when requested.

## Dependencies
- Depends on `flang/Parser/message.h`, `char-set.h`, and source/provenance types reachable from `AllCookedSources`.
- Uses `llvm::raw_ostream` for output and standard formatting/allocation facilities.
- Uses `common::visit` and localized message literal types from Flang support.

## Integration points
- Parser combinators in `basic-parsers.h` call `state.Say`, defer messages, merge failures, and attach contexts through this machinery.
- `DebugParser` emits trace messages with the same `Message` implementation.
- Feature-gated extension and deprecated parsers attach `LanguageFeature` hints that are rendered here.
- Downstream compiler drivers use `Messages::Emit()` to present parser diagnostics.

## Risks
- Message merging must not collapse distinct diagnostics with different attachments or severities.
- EOF handling backs up to the terminal newline for nicer output; location edge cases can affect diagnostics at end of file.
- Attachment chains can be shared, so `Attach()` copies shared context before mutation.
- Error limits and warnings-as-errors affect compiler exit behavior, not just text output.

## Test/build signals
- Diagnostic tests should check expected-token text, source locations, context truncation, duplicate suppression, feature warning hints, and EOF output.
- Parser recovery tests indirectly validate message merge and attachment behavior.
- Build/link failures here affect nearly all parser diagnostics.
