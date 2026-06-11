# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64FMV.td

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FMV.td`

Purpose: declarative mapping from AArch64 Function MultiVersioning feature spellings to ABI feature bits, priority bits, and LLVM backend feature names.

Important symbols/configuration:
- `class FMVExtension<string name, string enumeration>` defines fields:
  - `Name` for `target_version` / `target_clones`.
  - `FeatureBit` as `FEAT_<enum>`.
  - `BackendFeature`, usually same as `name`.
  - `PriorityBit` as `PRIOR_<enum>`.
- Individual defs enumerate supported FMV features such as `aes`, `bf16`, `bti`, `dotprod`, `lse`, `memtag`, `sve`, `sve2`, `sme`, `cssc`.
- Some defs override `BackendFeature`, e.g. `dpb -> ccpp`, `dpb2 -> ccdp`, `flagm2 -> altnzcv`, `frintts -> fptoint`, `rcpc2 -> rcpc-immo`.
- Priority override pseudo-features `P0`..`P7` are also modeled as `FMVExtension`s.

Dependencies/integration:
- Pure TableGen metadata, separate from regular extension dependency modeling.
- Comments explicitly say FMV backend-feature lists are LLVM-specific codegen choices, not dependency graphs.

Risks:
- Misalignment between FMV ABI bits and backend feature strings would affect multiversion dispatch/codegen behavior.
- Priority override features are encoded the same way as architectural features, so consumers must distinguish their semantics elsewhere.

Study notes:
- The file’s separation from normal `SubtargetFeature` modeling is intentional: FMV needs ABI-facing naming/priorities rather than feature dependency closure.
- Good starting point for tracing accepted `target_version`/`target_clones` feature spellings in AArch64.
