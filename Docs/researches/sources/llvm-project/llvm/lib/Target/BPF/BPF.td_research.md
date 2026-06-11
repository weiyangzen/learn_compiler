# Research: sources/llvm-project/llvm/lib/Target/BPF/BPF.td

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPF.td`
Purpose: TableGen definition of the BPF target, processors, features, asm writer/parser, and instruction-set root.
Important symbols/configuration: subtarget features `ALU32`, `DwarfRIS`, `MisalignedMemAccess`; processors `generic`, `v1`-`v4`, `probe`; `BPFAsmParser` with `HasMnemonicFirst = 0`; parser variant tokenizing characters; `BPF` target tying together instruction set and asm tools.
Dependencies: included TD files for registers, calling convention, instructions, GISel banks.
Integration role: source of generated matchers, encoders, and target metadata across the BPF backend.
Risks: feature names and parser tokenization directly affect frontend syntax and subtarget feature plumbing.
Study notes: essential high-level spec for generated BPF backend artifacts.
