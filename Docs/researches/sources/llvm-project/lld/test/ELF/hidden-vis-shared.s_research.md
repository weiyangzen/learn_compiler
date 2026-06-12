# Research: sources/llvm-project/lld/test/ELF/hidden-vis-shared.s
## Purpose
This file checks symbol visibility rules for hidden/protected definitions in shared and executable links.

## Important APIs/Data Structures
- The relevant data structures are symbol visibility bits, dynamic symbol table entries, relocation records, and diagnostics for non-exportable references.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, ELF metadata inspection.
- Notable symbols/labels: `_start`, `bar`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; `llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/shared.s -o %t2.o`; `ld.lld -shared %t2.o -o %t2.so`; `ld.lld %t.o %t2.so -o %t`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include relocation table shape is verified.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- external/input fixtures `shared.s`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Connects ELF symbol resolution, shared-library mode, dynamic symbol emission, relocation checks, and FileCheck diagnostics.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Visibility mistakes can expose private ABI, create invalid dynamic relocations against hidden symbols, or fail to diagnose references that cannot be satisfied by a shared object.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 7 RUN line(s), 2 CHECK-related line(s), and 18 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
