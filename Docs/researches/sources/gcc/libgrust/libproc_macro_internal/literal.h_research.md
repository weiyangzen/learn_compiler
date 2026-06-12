# Research: sources/gcc/libgrust/libproc_macro_internal/literal.h

## Purpose
Header for the C++ literal representation and parser/construction API mirrored by the Rust proc-macro bridge.

## Important APIs/Data Structures
Defines `LitKindTag`, `LitKindPayload`, `LitKind`, `Literal`, typed constructor helpers, `clone`, `drop`, `has_suffix`, and the extern parser function `Literal__from_string`.

## Control Flow
The header declares the discriminated representation and helper API; actual parsing and storage behavior is implemented in `literal.cc` or external parser hooks.

## Dependencies
Depends on `span.h`, `ffistring.h`, standard integer and string headers, and consumers in token-tree and proc-macro code.

## Integration Points
Integrates literal storage into token trees, public Rust wrappers, and the runtime registration mechanism.

## Risks
Union-backed tag layouts are ABI-sensitive, and many constructors take shortcuts such as `Span::make_unknown`, which means default-created literals carry weak location metadata.

## Test/Build Signals
Build signals are the explicit declarations and parser ABI function; no tests or assertions appear here.
