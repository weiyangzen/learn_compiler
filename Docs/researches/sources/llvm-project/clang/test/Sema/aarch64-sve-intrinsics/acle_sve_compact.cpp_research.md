# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_compact.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_compact.cpp`
- Purpose: checks `svcompact` availability differs between plain SVE and SME streaming mode with `sme2p2`.
- Key symbols/config: one `RUN` with `+sve`, one with `+sme`; positive function adds `target("sme2p2")` and is streaming; negative function is also streaming but lacks that feature.
- Integration role: validates composite feature rule in diagnostics: allowed with `(sve)` or `(sme, sme2p2)`.
- Risks/study notes: compact but important because it encodes a nontrivial disjunction rather than a simple single-feature requirement.
