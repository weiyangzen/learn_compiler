# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-test/src/wasm.rs

## Purpose
This file provides the wasm32 version of `stdarch-test` disassembly support by converting the current wasm binary into text and extracting shim functions.

## Important APIs/Data Structures
- `disassemble_myself() -> HashSet<Function>`.
- `Function { name, instrs }`.

## Control Flow
The function obtains the current wasm path from `std::env::args().next()`, prints the binary to text with `wasmprinter::print_file`, and then scans trimmed lines. For each `(func ...)` entry it collects following lines as instructions until an end marker, strips the leading `$` from the function name, and retains only functions whose names contain `stdarch_test_shim`.

## Dependencies
- `wasmprinter`.
- Standard collections and environment access.

## Integration Points
`stdarch-test/src/lib.rs` selects this module on `target_arch = "wasm32"`, letting the same `assert` API work across native and wasm builds.

## Risks
- The parser depends on specific `wasmprinter` text formatting, which is why the manifest pins an exact crate version.
- Function-end detection is text-structure-based rather than syntax-tree-based.

## Test/Build Signals
The pinned wasm disassembly dependency in the manifest is a direct signal that this parser is intentionally coupled to one text format.
