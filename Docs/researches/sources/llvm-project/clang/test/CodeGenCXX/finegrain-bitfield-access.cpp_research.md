# Research: sources/llvm-project/clang/test/CodeGenCXX/finegrain-bitfield-access.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/finegrain-bitfield-access.cpp`

- Purpose: checks `-ffine-grained-bitfield-accesses` narrows loads/stores to natural subfield widths when possible, and that ASan disables this split behavior.
- Important symbols/config: structs `S1`, `S2`, `S3`; accessor/mutator functions for 8-, 16-, and 32-bit bitfields; `SANITIZE` prefix shows fallback wide accesses.
- Dependencies/integration: exercises layout-aware bitfield load/store selection and sanitizer interaction.
- Risks/study notes: important tradeoff: fine-grained access is better for codegen, but sanitizers require wider accesses to preserve instrumentation semantics.
