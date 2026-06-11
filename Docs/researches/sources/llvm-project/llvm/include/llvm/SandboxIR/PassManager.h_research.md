# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/PassManager.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/PassManager.h`
Purpose: generic pass manager template plus concrete function and region pass managers.

Important symbols/configuration: `PassManager<ParentPass, ContainedPass>` stores owned pass sequence; `CreatePassFunc` builds passes from parsed pipeline components; pipeline grammar supports pass names, `<args>`, `(aux args)`, nesting, and comma delimiters. Concrete types are `FunctionPassManager` and `RegionPassManager`.

Dependencies: builds on `Pass.h`, `DenseMap`, `STLExtras`, `Debug`, `Compiler.h`.

Integration role: this is the orchestration layer for SandboxIR pipelines. It doubles as a pass itself, enabling nested pass-manager pipelines.

Risks: parser exits the process with `exit(1)` on malformed pipeline strings or unknown passes instead of returning `Error`; that is simple but hostile to library-style embedding. The state machine is subtle, especially `AuxArgsEnded`, where subsequent control flow flips to `ScanArgs` after adding the pass. All parsing is string-based and opaque to individual passes.

Study notes: understand the grammar and state transitions before changing pipeline syntax. `print()` serializes nested managers using the same tokens.
