# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinException.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/WinException.cpp`
- Purpose: emits Windows exception/unwind metadata across multiple personalities and ABIs: SEH, C++ EH, CLR EH, funclets, and fallback Itanium-style LSDA where needed.
- Important symbols: lifecycle methods `beginFunction`, `endFunction`, `beginFunclet`, `endFunclet`, `markFunctionEnd`; helpers like `emitCSpecificHandlerTable`, `emitCXXFrameHandler3Table`, `emitExceptHandlerTable`, `emitCLRExceptionTable`, `computeIP2StateTable`, and `emitEHRegistrationOffsetLabel`; local `InvokeStateChangeIterator` reconstructs EH-state transitions from EH labels and calls.
- Dependencies/configuration: driven by target triple (`x86`, AArch64, Thumb), `usesWindowsCFI`, object-file personality/LSDA encodings, `WinEHFuncInfo`, frame-lowering APIs, COFF image-relative relocations, funclet structure, and module flags such as `ehcontguard` / `eh-asynch`.
- Integration role: target-specific `EHStreamer` subclass for Windows that combines unwind directives (`.seh_*`/WinCFI) with language-specific xdata/LSDA generation, plus module-level safeSEH and ehcont metadata emission.
- Risks/study notes: this file carries many ABI contracts and multiple table formats. State numbering, funclet boundaries, and label-relative offsets must align with earlier WinEH preparation passes. There are architecture-specific branches, partial NYI notes (`CLR` filters), and duplication-sensitive logic for nested funclets/clauses.
