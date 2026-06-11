# Research: sources/llvm-project/clang/lib/Basic/Targets/BPF.cpp

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/BPF.cpp`
- Purpose: Implements BPF builtin registration, CPU-name validation, macro emission by ISA version, and a minimal feature handler.
- Important symbols/config: CPU versions `generic/v1/v2/v3/v4/probe`; `getTargetDefines()` maps CPU choice to `__BPF_CPU_VERSION__` and feature macros such as `__BPF_FEATURE_JMP32`, `__BPF_FEATURE_ALU32`, `__BPF_FEATURE_GOTOX`; `handleTargetFeatures()` only tracks `+alu32`.
- Dependencies/integration: builtins come from generated `BuiltinsBPF.inc`; CPU naming and macros are front-end visible ABI/ISA contracts for eBPF code generation.
- Risks: `std::stoi` on `CPU.substr(1)` assumes valid `vN` input after earlier filtering; feature-state is intentionally sparse, so front-end and backend capability checks can diverge if more BPF features appear without corresponding updates.
- Study notes: `probe` is special-cased to version 0 and short-circuits feature macros; the file is mostly a version-to-macro mapping layer.
