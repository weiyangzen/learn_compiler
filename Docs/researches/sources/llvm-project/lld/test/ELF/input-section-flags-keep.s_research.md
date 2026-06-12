# Research: sources/llvm-project/lld/test/ELF/input-section-flags-keep.s
## Purpose
This file tests linker-script or option handling of input section flags and preservation/removal behavior. Source comments emphasize: # Check that INPUT_SECTION_FLAGS can be used within KEEP, and affects what

## Important APIs/Data Structures
- Important structures are input section flags (`SHF_ALLOC`, execute/write bits and related attributes), linker-script section patterns, and output section flags.
- Target coverage in this file is x86-64.
- Specific exercised features: section garbage collection, ELF metadata inspection.
- Notable sections/directives: `.text`, `.sec1`, `.sec2`.
- Notable symbols/labels: `_start`, `keep`, `collect`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `echo "SECTIONS { \`; `. = SIZEOF_HEADERS; \`; `.keep : { KEEP( INPUT_SECTION_FLAGS(!SHF_WRITE) *(.sec*)) } \`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.
- Expected outcomes include absence checks guard against unwanted output.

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
- Contains 7 RUN line(s), 2 CHECK-related line(s), and 27 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
