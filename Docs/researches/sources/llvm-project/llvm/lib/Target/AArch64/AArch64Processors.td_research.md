# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Processors.td

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Processors.td`
- Purpose: Central TableGen database for AArch64 processor models, tuning features, architectural feature sets, and processor aliases.
- Important symbols: many `Tune*` `SubtargetFeature`s, `ProcessorFeatures` lists, `ProcessorModel` definitions, and `ProcessorAlias` entries such as `apple-latest -> apple-m5` and `cobalt-100 -> neoverse-n2`.
- Dependencies: Relies on many feature/model definitions from other AArch64 TableGen files (`Feature*`, `HasV*Ops`, `*Model`). Uses TableGen list operators like `!listconcat` and `!listremove`.
- Integration role: Drives `-mcpu` behavior by combining scheduling model, architectural feature enablement, and tuning knobs. Also exposes compatibility aliases for frontend/bitcode/toolchain stability.
- Risks: Large hand-maintained matrix. Mismatches between `ProcessorFeatures.*` and corresponding `Tune*` implications can produce subtle codegen or scheduling differences. Comments show known frontend/backend version-model compromises for Apple targets.
- Study notes: Separate “architectural capability” lists from “tuning” lists when reading. The bottom `ProcessorModel` mapping is the entrypoint for actual user-visible CPU names.
