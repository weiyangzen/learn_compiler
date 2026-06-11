# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-x100.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-x100.c`
Purpose: similar broad coverage for `spacemit-x100`, with the notable addition of hypervisor support. Important symbols include base `h`, augmented hypervisor `sha`, several `sh*` hypervisor control extensions, `ssstateen`, `xsmtvdot`, plus the same vector-crypto and privilege families seen in other SpacemiT presets. Integration role: verifies that `-mcpu` can imply both ISA and virtualization-management capabilities. Risk/study note: the ISA string here is a dense summary of privilege-stack enablement.
