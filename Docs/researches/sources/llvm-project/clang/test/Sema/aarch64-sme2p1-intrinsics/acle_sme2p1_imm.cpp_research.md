# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2p1-intrinsics/acle_sme2p1_imm.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p1-intrinsics/acle_sme2p1_imm.cpp`
- Purpose: immediate-range diagnostics for SME2.1 `svreadz_hor_*` tile-to-vector intrinsics.
- Key symbols/config: `RUN` enables `+sme +sme2p1 +bf16`; all cases use `-1` to force unsigned wrap diagnostics.
- Coverage: tile index validation across `za8`, `za16`, `za32`, `za64`, and multiple `za128` typed forms including `bf16`.
- Integration role: verifies new SME2.1 read-zero intrinsics were added with correct per-tile bounds in Clang’s builtin metadata.
- Risks/study notes: only horizontal single-vector read forms are visible here; no slice-range or feature-negative cases.
