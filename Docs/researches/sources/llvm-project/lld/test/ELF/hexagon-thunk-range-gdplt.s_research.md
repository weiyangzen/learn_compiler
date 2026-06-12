# Research: sources/llvm-project/lld/test/ELF/hexagon-thunk-range-gdplt.s
## Purpose
This file validates LLD ELF support for the Hexagon target, including relocations, PLT/GOT, TLS models, attributes, eflags, and thunk generation. Source comments emphasize: # Test thunk range scenarios for Hexagon R_HEX_GD_PLT_B22_PCREL relocations. # Same ±8MB range as regular calls. # Setup for TLS Global Dynamic calls

## Important APIs/Data Structures
- Important structures include Hexagon relocation types, packetized instructions, `.got`, `.plt`, TLS relocations, thunks, attributes, e_flags, and linker-script section placement.
- Target coverage in this file is Hexagon.
- Specific exercised features: shared object linking, disassembly or raw section inspection, multi-input lit fixture generation.
- Notable sections/directives: `.tdata`.
- Notable symbols/labels: `_start`, `more_code`, `tls_var_close`, `tls_var_far`, `tls_var_distant`.
- Relocation or modifier cues: `R_HEX_GD_PLT_B22_PCREL`, `@function`, `@PCREL`, `@GDGOT`, `@GDPLT`, `@progbits`, `@object`, `@plt`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=hexagon-unknown-elf main.s -o main.o`; `ld.lld -shared main.o -o test.so`; `llvm-objdump -d --no-show-raw-insn test.so | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-objdump`.
- Expected outcomes include instruction encoding/layout is verified by disassembly.

## Dependencies
- requires `hexagon`
- target triples `hexagon-unknown-elf`
- tools `llvm-mc`, `ld.lld`, `llvm-objdump`, `split-file`, `FileCheck`

## Integration Points
- Integrates target backend relocation logic with assembler input, synthetic sections, linker scripts, dynamic linking, and objdump/readobj validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Hexagon has target-specific instruction encodings and range limits; relaxation, thunk placement, TLS transformation, or attribute merging errors can create binaries that disassemble plausibly but branch or relocate incorrectly.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 31 CHECK-related line(s), and 85 total source lines.
- Primary validation tools: `FileCheck`, `llvm-objdump`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `hexagon`.
