# Research: sources/llvm-project/lld/test/ELF/init_fini_priority.s
## Purpose
This file checks handling and ordering of ELF initialization and finalization arrays/legacy sections. Source comments emphasize: OBJ:       3 .init_array OBJ-NEXT:  4 .init_array.100 OBJ-NEXT:  5 .init_array.5

## Important APIs/Data Structures
- Focuses on `.init`, `.fini`, `.init_array`, `.fini_array`, priority suffixes, section types, and output ordering.
- Target coverage in this file is x86-64.
- Specific exercised features: disassembly or raw section inspection.
- Notable sections/directives: `.init_array`, `.init_array.100`, `.init_array.5`, `.fini_array`, `.fini_array.100`, `.fini_array.5`.
- Notable symbols/labels: `_start`.
- Relocation or modifier cues: `@init_array`, `@fini_array`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; `llvm-objdump --section-headers %t | FileCheck %s --check-prefix=OBJ`; `ld.lld %t -o %t.exe`; `llvm-objdump -s %t.exe | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-objdump`.
- Expected outcomes include check prefixes: OBJ.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`

## Integration Points
- Connects input-section classification with output-section sorting, script defaults, and objdump/readobj assertions.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Constructor/destructor ordering is startup-critical; wrong section type handling or priority sorting changes program initialization behavior.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 4 CHECK-related line(s), and 49 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
