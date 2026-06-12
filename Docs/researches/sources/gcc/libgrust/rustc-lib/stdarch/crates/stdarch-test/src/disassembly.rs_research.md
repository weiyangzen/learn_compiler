# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-test/src/disassembly.rs

## Purpose
This file disassembles the current test executable on native targets and parses the result into a searchable set of functions for instruction-level assertions.

## Important APIs/Data Structures
- `normalize(symbol) -> String`.
- `disassemble_myself() -> HashSet<Function>`.
- `parse(output: &str) -> HashSet<Function>`.
- `Function { name, instrs }` from the parent module.

## Control Flow
`disassemble_myself` locates the current executable and chooses a platform tool: `dumpbin` for MSVC x86_64 Windows, `otool -vt` for macOS, or `objdump --disassemble` elsewhere. It logs command status and stderr, then passes the text to `parse`. The parser scans for symbol headers containing `stdarch_test_shim`, normalizes the symbol name, collects following instruction lines until the next header or blank line, strips platform-specific address/byte prefixes, and stores the instruction strings in a `HashSet`.

## Dependencies
- `std::process::Command`.
- `cc::windows_registry` on MSVC Windows.
- `rustc-demangle`.
- Standard collections and environment access.

## Integration Points
`stdarch-test/src/lib.rs` initializes a global disassembly set from this module and uses it in `assert`. The parser’s symbol normalization must align with names produced by the procedural macros that generate shim functions.

## Risks
- Output-format assumptions are platform- and tool-specific.
- The parser intentionally ignores most symbols and focuses on shim functions, so naming drift can break all assertions.
- Native disassembly tools must be installed and reachable.

## Test/Build Signals
Verbose debug printing of the first 100 lines and parsed headers indicates this code is designed to help diagnose CI disassembly failures, not just assert silently.
