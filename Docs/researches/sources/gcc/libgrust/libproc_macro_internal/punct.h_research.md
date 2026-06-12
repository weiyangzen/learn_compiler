# Research: sources/gcc/libgrust/libproc_macro_internal/punct.h

## Purpose
Header declaring punctuation token layout and spacing semantics for the C++ side of the proc-macro bridge.

## Important APIs/Data Structures
Defines `Spacing`, `Punct { ch, spacing, span }`, and `make_punct`.

## Control Flow
No control flow exists in the header beyond the declared factory method.

## Dependencies
Depends on `span.h` and standard integer headers.

## Integration Points
Integrates punctuation tokens into token trees and Rust FFI mirrors.

## Risks
ABI compatibility is important because Rust reads these fields directly; the header also encodes no validation rules, so misuse is possible.

## Test/Build Signals
Build signals are declaration-only.
