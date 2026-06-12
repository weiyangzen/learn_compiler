# Research: sources/llvm-project/flang/lib/Parser/prescan.h

## Purpose

`prescan.h` declares `Prescanner`, the interface and state machine for Flang's prescanning phase. The header describes the phase's responsibilities: line continuation, comment removal, fixed-form card margins, fixed-form character literal padding, include expansion, and driving the source preprocessor.

## Important APIs and Data Structures

- Public configuration methods set preprocessing-only mode, include expansion, source form, encoding, and fixed-form column limit.
- Public scanning methods are `Prescan(ProvenanceRange)`, `Statement()`, and `NextLine()`.
- Preprocessor callbacks include `IsAtEnd()`, `IsNextLinePreprocessorDirective()`, `TokenizePreprocessorDirective()`, and `GetCurrentProvenance()`.
- Compiler directive support includes sentinel registration and sentinel recognition overloads.
- `LineClassification` is the private classification record used to route line handling.
- State fields track source bounds, current line/column, directive sentinel, continuation state, character literal state, preprocessing state, fixed/free form, nesting, feature controls, and directive sentinel Bloom-filter data.

## Control Flow

The public API configures a `Prescanner`, then `Prescan()` scans a provenance range into a shared `CookedSource`. Private helpers advance through source characters, classify lines, tokenize statement content, process continuations, and emit tokens. Source position state flows through `start_`, `limit_`, `nextLine_`, `at_`, and `column_`; provenance is derived by offsetting from `startProvenance_`.

## Dependencies

The header depends on parser character utilities, message/provenance/token-sequence types, language feature controls, `Preprocessor`, `CookedSource`, and `AllSources`. It exposes diagnostics through `Messages` and warning helpers parameterized by Fortran language features and usage warnings.

## Integration Points

`Prescanner` sits between source loading/preprocessing and grammar parsing. It writes to `CookedSource`, consults `Preprocessor`, reads source bytes through `AllSources`, and exposes callbacks used by preprocessing logic. Compiler directive sentinel registration is an integration hook for OpenMP/OpenACC/CUDA and other directive parsers.

## Risks

Most private state fields are interdependent. Incorrect updates to `at_`, `nextLine_`, `column_`, `directiveSentinel_`, or continuation flags can desynchronize provenance, skip source, or emit malformed cooked text. The header also encodes many source-form distinctions; adding features without preserving fixed/free form invariants can break legacy Fortran behavior.

## Test and Build Signals

Build signals include all prescan users compiling against this interface. Runtime signals include correct source location diagnostics, correct behavior under preprocessing-only mode, include expansion toggles, fixed-form column limits, source-form changes, and directive sentinel recognition.
