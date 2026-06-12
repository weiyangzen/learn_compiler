# Research: sources/llvm-project/lld/test/ELF/input-section-flags.s
## Purpose
This file tests linker-script or option handling of input section flags and preservation/removal behavior. Source comments emphasize: # Test the INPUT_SECTION_FLAGS feature. It prefixes an input section list and # restricts matches to sections that have the required flags and do not have # any of the must not have flags.

## Important APIs/Data Structures
- Important structures are input section flags (`SHF_ALLOC`, execute/write bits and related attributes), linker-script section patterns, and output section flags.
- Target coverage in this file is x86-64.
- Specific exercised features: ELF metadata inspection.
- Notable sections/directives: `.sec.a`, `.sec.ax`, `.sec.aw`, `.sec.aM`, `.sec.aMS`.
- Notable symbols/labels: `_start`, `s1`, `s2`, `s3`, `s4`, `s5`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `echo "SECTIONS { \`; `.outsec1 : { INPUT_SECTION_FLAGS(SHF_ALLOC & !SHF_EXECINSTR & \`; `!SHF_WRITE & !SHF_MERGE) *(.sec.*) } \`; `... (40 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Connects section-header parsing, script matching, output-section synthesis, and readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Incorrect flag propagation can make sections writable, executable, allocatable, or discardable contrary to input intent and script policy.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 44 RUN line(s), 12 CHECK-related line(s), and 117 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
