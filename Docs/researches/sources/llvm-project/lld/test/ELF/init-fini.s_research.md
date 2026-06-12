# Research: sources/llvm-project/lld/test/ELF/init-fini.s
## Purpose
This file checks handling and ordering of ELF initialization and finalization arrays/legacy sections. Source comments emphasize: Should use "_init" and "_fini" by default when fills dynamic table BYDEF: INIT 0x11010 BYDEF: FINI 0x11020

## Important APIs/Data Structures
- Focuses on `.init`, `.fini`, `.init_array`, `.fini_array`, priority suffixes, section types, and output ordering.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, ELF metadata inspection, archive extraction behavior.
- Notable symbols/labels: `_start`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then packages archive inputs with `llvm-ar`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; `ld.lld -shared %t -o %t2`; `llvm-readobj --dynamic-table %t2 | FileCheck --check-prefix=BYDEF %s`; `ld.lld -shared %t -o %t2 -init _foo -fini _bar`; `... (17 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include check prefixes: BYDEF, OVR, UNDEF, SHARED, NOENTRY.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-ar`, `FileCheck`

## Integration Points
- Connects input-section classification with output-section sorting, script defaults, and objdump/readobj assertions.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Constructor/destructor ordering is startup-critical; wrong section type handling or priority sorting changes program initialization behavior.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 21 RUN line(s), 0 CHECK-related line(s), and 62 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
