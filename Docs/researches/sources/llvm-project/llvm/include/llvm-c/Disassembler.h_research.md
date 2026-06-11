# Research: sources/llvm-project/llvm/include/llvm-c/Disassembler.h

Source group: `group-006148-a3a94e61d366`
Grouped report: `Docs/researches/groups/group-006148-a3a94e61d366_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Disassembler.h`
- Purpose: public C interface for target disassembly, including symbolic disassembly hooks.
- Important symbols/configuration: disassembler creation overloads progress from triple-only to triple+CPU to triple+CPU+feature string (`LLVMCreateDisasm*`); `LLVMSetDisasmOptions` supports formatting options like markup, immediate hex printing, alternate printer variant, comments, latency, and color.
- Core runtime API: `LLVMDisasmInstruction` takes raw bytes, PC, and an output buffer, returning decoded instruction size or zero on failure; `LLVMDisasmDispose` tears down the context.
- Dependencies: includes `DisassemblerTypes.h`, `ExternC.h`, `Visibility.h`; symbolic decoding behavior depends on the callback types and reference conventions defined in `DisassemblerTypes.h`.
- Integration role: front door for embedding LLVM MC disassembly in tooling such as objdump-like utilities, profilers, debuggers, or binary analysis wrappers.
- Risks: success depends on target triple/CPU/feature correctness; output is buffer-based and caller-managed; symbolic disassembly is callback-driven and target-specific, so consumers must match the expected `TagType` contract.
- Study notes: conceptually this header is thin; most semantics live in the callback protocol and option bits rather than in complex object models.
