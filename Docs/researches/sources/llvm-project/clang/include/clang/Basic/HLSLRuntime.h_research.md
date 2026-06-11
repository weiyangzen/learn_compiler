# Research: sources/llvm-project/clang/include/clang/Basic/HLSLRuntime.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/HLSLRuntime.h`
- Purpose: HLSL runtime/environment helpers bridging LLVM triples and Clang HLSL concepts.
- Important symbols: `getStageFromEnvironment` maps `llvm::Triple::EnvironmentType` values to `ShaderStage` by arithmetic offset from `Triple::Pixel`; `isInitializedByPipeline` recognizes address spaces initialized by pipeline input. `ENUM_COMPARE_ASSERT` static assertions enforce enum correspondence.
- Dependencies: depends on `AddressSpaces.h`, `LangOptions.h`, `llvm::Triple`, and `ShaderStage`.
- Integration role: compile-time validation and utility mapping for HLSL target environments, likely used where target triple environment selects shader stage semantics.
- Risks: `getStageFromEnvironment` assumes LLVM and Clang enums stay numerically aligned and contiguous; the static asserts mitigate this, but the arithmetic mapping is intentionally brittle if either side changes shape.
- Study notes: the many `static_assert`s are the main point of this header; it is a guardrail against cross-project enum drift.
