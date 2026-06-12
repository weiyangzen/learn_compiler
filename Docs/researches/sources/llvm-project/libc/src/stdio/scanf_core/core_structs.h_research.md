# Research: sources/llvm-project/libc/src/stdio/scanf_core/core_structs.h

## Purpose

`core_structs.h` defines the shared data model and error codes for scanf-core parsing and conversion.

## Important APIs/data structures

Important data structures are `LengthModifier`, `FormatFlags`, `FormatSection`, and `ErrorCodes`. `FormatSection` stores raw text, conversion metadata, output pointer, conversion character, and scan-set bitset.

## Control flow

There is no runtime control flow beyond the test-only equality operator. Parser instances populate `FormatSection`; converters read it; the main loop uses error codes to decide assignment counting and termination.

## Dependencies

Dependencies include bitset, string view, config macros, integer types, and size types.

## Integration points

This header is the contract between scanf parser, converter dispatch, concrete converters, and readers.

## Risks

Risks include changing enum values used by tests, forgetting that `output_ptr` is null exactly for `NO_WRITE`, and scan-set equality/bitset behavior for bracket conversions.

## Test/build signals

Build signals are successful compilation of all scanf-core headers. Test signals include parser equality tests, scan-set parsing, assignment suppression, and error-code handling.
