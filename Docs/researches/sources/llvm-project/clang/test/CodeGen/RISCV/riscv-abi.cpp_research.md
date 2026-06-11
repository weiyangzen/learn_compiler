# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-abi.cpp

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-abi.cpp`
- Purpose: tests C++ aggregate ABI lowering on RISC-V, specifically inherited fields and inheritance shape effects on argument/return coercion.
- Important symbols/config: parent/child structs cover plain inheritance, mixed int/float layouts, virtual inheritance, and diamond inheritance; `FileCheck` compares ILP32/LP64 with and without FP ABIs.
- Dependencies: `<stdint.h>` only; checks target-specific IR signatures rather than body logic.
- Integration role: ensures Clang’s C++ record layout feeds the RISC-V ABI classifier correctly, especially that inherited subobjects count like direct fields for register passing.
- Risks: comments note unused prefixes and one check prefix typo-like string `ILP32F-ILP64D`; these tests are sensitive to ABI policy changes and C++ layout details.
- Study notes: virtual inheritance is the main “force indirect passing” case here; diamond inheritance without virtual bases still flattens into two floats.
