# Research: sources/llvm-project/clang/test/Driver/riscv-rvv-vector-bits.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/riscv-rvv-vector-bits.c`
- Purpose: tests `-mrvv-vector-bits` and the `riscv_rvv_vector_bits` type attribute.
- Important configuration: supported fixed widths map to `-mvscale-min/max`, `scalable` emits no fixed vscale bounds, `zvl` requires vector length info from ISA, and attribute use requires compatible `-mrvv-vector-bits`.
- Dependencies: compile-only diagnostics plus `-###` output, RVV builtin types/attributes visible in source.
- Integration role: bridges driver-level vector-length policy to frontend type validation.
- Risks: sensitive to both target-feature parsing and attribute semantic rules; easy ABI/codegen impact if wrong.
- Study note: this is one of the few files combining driver flags with source-level attribute semantics.
