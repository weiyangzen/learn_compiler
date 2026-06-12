# Research: sources/llvm-project/flang/include/flang/Parser/unparse.h

## Purpose

This header declares the public unparsing API that converts a parsed `Program`, expression, or other parse-tree fragment back to Fortran source text.

## Important APIs/data structures

- `preStatementType` is a callback invoked before each statement is unparsed, receiving the statement source, output stream, and indentation.
- `AnalyzedObjectsAsFortran` supplies callbacks to print analyzed expression, assignment, and procedure-call objects instead of original parse-tree forms.
- `Unparse` is a templated entry point taking output stream, root node, language options, encoding, keyword capitalization choice, backslash escape policy, optional pre-statement callback, and optional analyzed-object callbacks.
- Explicit extern template declarations are provided for `Program` and `Expr`.

## Control flow

Consumers call `Unparse` with a parse-tree root. The implementation, defined elsewhere, traverses the node tree and writes Fortran text to the stream. Optional callbacks intercept statement boundaries and semantically analyzed objects, allowing diagnostic, formatting, or lowered-expression integrations.

## Dependencies

The header depends on `char-block.h`, `characters.h`, `common::LangOptions`, LLVM `raw_ostream`, and forward declarations for parser and evaluate nodes.

## Integration points

- Parser round-trip tests and frontend dump options use `Unparse`.
- Semantic phases can provide `AnalyzedObjectsAsFortran` callbacks to print analyzed expressions and calls.
- Statement-aware tooling can hook `preStatementType` for source annotations or mapping.
- Encoding and language options connect unparsing to frontend configuration.

## Risks

- Template declaration in the header requires implementations and explicit instantiations to stay synchronized.
- Printing analyzed objects instead of parse-tree syntax can change output fidelity.
- Formatting behavior depends on language options, encoding, and escaping flags, so callers must pass consistent frontend settings.

## Test/build signals

Tests should include parse/unparse round trips for programs and expressions, callback invocation before statements, capitalization and escaping options, and analyzed expression/call substitution paths. Build signals include successful linkage of explicit `Program` and `Expr` instantiations.
