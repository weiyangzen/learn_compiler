# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/OrcABISupport.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/OrcABISupport.cpp`
- Purpose: ABI-specific machine-code emitters for ORC trampolines, indirect stubs, and lazy-call resolver entrypoints across multiple architectures.
- Important symbols/config: `stubAndPointerRangesOk`; per-ABI writers like `OrcAArch64::writeResolverCode`, `OrcX86_64_*::writeTrampolines`, `OrcI386`, `OrcMips32_Base`, `OrcMips64`, `OrcRiscv64`, `OrcLoongArch64`; constants such as `StubSize`, `PointerSize`, and maximum stub-to-pointer displacement.
- Dependencies: `ExecutorAddr`, ABI trait classes from `OrcABISupport.h`, raw instruction encodings, alignment helpers, debug logging.
- Integration role: generates the executable glue that powers lazy compilation and indirect-call patching in ORC.
- Risks: architecture code is literal instruction encoding with hardcoded offsets; any mismatch in calling convention, save/restore set, displacement calculation, or endianness handling is catastrophic; multiple functions assert address-range constraints rather than recovering.
- Study notes: each target follows the same three jobs: resolver code, trampoline block, indirect stubs block. Compare architectures structurally rather than instruction-by-instruction first.
