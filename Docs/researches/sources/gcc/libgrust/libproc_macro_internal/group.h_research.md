# Research: sources/gcc/libgrust/libproc_macro_internal/group.h

## Purpose
Header for the C++ `Group` representation used in proc-macro token trees and mirrored by Rust bridge code.

## Important APIs/Data Structures
Defines `Delimiter`, `Group { delimiter, stream, span }`, and static helpers `make_group` and `drop`.

## Control Flow
No direct control flow exists in the header beyond the declared factory and destructor-like helper.

## Dependencies
Depends on `span.h` and `tokenstream.h`.

## Integration Points
Integrates the grouped-token layout across C++ runtime code and Rust FFI mirrors.

## Risks
Because the struct is passed by value inside unions and across FFI boundaries, layout or ownership changes are particularly risky.

## Test/Build Signals
Build signals are declaration-level only; no tests are attached.
