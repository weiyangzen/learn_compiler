# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/panic.c

## Purpose
This file is a minimal C-to-Go callback trigger for panic propagation tests. It exists so a Go test can ask C to invoke a Go-exported panic callback, verifying how panics cross the cgo boundary.

## Important APIs/Data Structures
- External declaration: `extern void panic_callback();`
- Wrapper function: `call_callback(void)`

There are no custom data structures.

## Control Flow
`call_callback` directly invokes `panic_callback`. The C side adds no recovery, conditionals, or translation logic, which keeps the panic semantics attributable to the Go/runtime boundary.

## Dependencies
- A matching exported Go symbol named `panic_callback`.

## Integration Points
- Used by a runtime cgo test to force a Go panic from a C-mediated call stack.
- The separate C file avoids mixing C definitions into a Go file using `//export`.

## Risks
- If the exported Go symbol is absent or mismatched, linking fails.
- Because there is no C-side error handling, any unexpected behavior during callback execution terminates or unwinds according to runtime policy.

## Test/Build Signals
- Test-only location and tiny surface indicate a fixture role.
- The filename and direct callback shape strongly signal a targeted panic-boundary regression test.
