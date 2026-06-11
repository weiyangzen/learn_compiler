# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/CMakeLists.txt

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/CMakeLists.txt`
- **Purpose / symbols:** Defines the `LLVMAArch64Desc` component library and lists the MC target-description translation units in this subset. It links against `AArch64Info`, `AArch64Utils`, `BinaryFormat`, `CodeGenTypes`, `MC`, `Support`, and `TargetParser`.
- **Dependencies / integration:** Registers a dependency on `AArch64CommonTableGen`, which is essential because many source files include generated `.inc` tables. The include-directory hack exposes parent private headers and the binary dir for generated files.
- **Risks / study notes:** Build correctness depends on the file list staying aligned with the target-registration code and generated tables. The explicit include-directory hack is a maintenance smell: refactors that move headers or generated outputs can break this component unexpectedly.
