# Research: sources/llvm-project/llvm/lib/Bitcode/Writer/BitcodeWriterPass.cpp

Source group: `group-006266-e9f193e72cf2`
Grouped report: `Docs/researches/groups/group-006266-e9f193e72cf2_research.md`

## `sources/llvm-project/llvm/lib/Bitcode/Writer/BitcodeWriterPass.cpp`

Purpose: this file exposes the bitcode writer as both a new-pass-manager pass and a legacy `ModulePass`.

Important symbols/configuration:
- `BitcodeWriterPass::run` is the NPM entry point. It optionally requests `ModuleSummaryIndexAnalysis` when `EmitSummaryIndex` is enabled, then calls `WriteBitcodeToFile`.
- `WriteBitcodePass` is the legacy pass wrapper. It stores `raw_ostream &OS` and `ShouldPreserveUseListOrder`, writes plain bitcode in `runOnModule`, and declares `setPreservesAll()`.
- `INITIALIZE_PASS_*` macros register the legacy pass under `"write-bitcode"`.
- `createBitcodeWriterPass` and `isBitcodeWriterPass` are the legacy API hooks.

Dependencies:
- Depends on pass infrastructure, `ModuleSummaryAnalysis`, and the public writer API in `BitcodeWriter.h`.

Integration role:
- This is the pipeline-facing adapter layer. It does not serialize directly; it bridges pass managers to the implementation in `BitcodeWriter.cpp`.
- The NPM path can emit summary indexes and module hashes; the legacy path shown here always writes without summary/hash emission.

Risks:
- There is a feature gap between pass-manager variants: legacy `WriteBitcodePass` ignores summary index and module-hash emission entirely.
- The default legacy constructor writes to `dbgs()`, which is easy to misuse if instantiated implicitly.
- The pass reports all analyses preserved because it is output-only; that is correct only as long as writing never mutates the module.

Study notes:
- If behavior differs between `opt`/new PM and older pass pipelines, check this file first.
- The real serialization logic is elsewhere; this file is mainly about pass registration and option plumbing.
