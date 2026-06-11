# Research: sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/tu-summary.json

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/tu-summary.json`
Valid UnsafeBufferUsage TU-summary. It records per-entity unsafe buffer facts as repeated `[{"@": id}, ptrLevel]` entries, alongside `id_table`, linkage, and compilation-unit namespace. Study note: repeated entity ids with different pointer levels are expected and meaningful.
