# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/aarch32.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/aarch32.cpp`
Implements generic ARM/Thumb JITLink utilities: immediate/register encoders/decoders, opcode validation, implicit-addend readers, fixup application, GOT entry creation, and interworking stub generation for pre-v7/v7 targets. Important symbols include the many `encode*`/`decode*` helpers, `FixupInfoTable`, `readAddend*`, `applyFixup*`, `GOTBuilder`, `StubsManager_prev7`, `StubsManager_v7`, and `needsStub`. Dependencies are `aarch32.h`, memory flag helpers, endian utilities, target flag support, and `ManagedStatic` for dynamic fixup tables. Risks/study notes: correctness depends heavily on opcode masks and target flags (`ThumbSymbol`), branch range checks differ by encoding mode (`J1J2BranchEncoding`), and stub selection mutates call/branch behavior to preserve ARM/Thumb interworking semantics.
