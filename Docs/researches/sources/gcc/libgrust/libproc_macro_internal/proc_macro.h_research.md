# Research: sources/gcc/libgrust/libproc_macro_internal/proc_macro.h

## Purpose
Primary C++ header for proc-macro registration payloads, macro function-pointer types, and the runtime availability probe.

## Important APIs/Data Structures
Defines `CustomDeriveMacro`, `AttributeMacro`, `BangMacro`, the `CustomDerive`, `Attribute`, `Bang`, `ProcmacroTag`, `ProcmacroPayload`, `Procmacro`, `ProcmacroArray`, and `bridge_is_available`.

## Control Flow
There is no runtime flow in the header, but its types are the schema used when GCC Rust registers procedural macros and later invokes them.

## Dependencies
Depends on the literal, token-stream, token-tree, group, punct, ident, and registration headers.

## Integration Points
Integrates all bridge token types into one registration ABI that can describe derive, attribute, and bang macros.

## Risks
Because it mixes unions, function pointers, and shared token types, even small signature or layout changes are high-risk ABI changes across the proc-macro stack.

## Test/Build Signals
Build signals are the exposed registration types and symbol declarations; no tests or static assertions exist.
