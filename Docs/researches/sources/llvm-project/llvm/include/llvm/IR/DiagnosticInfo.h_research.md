# Research: sources/llvm-project/llvm/include/llvm/IR/DiagnosticInfo.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DiagnosticInfo.h`
Purpose: declares LLVM’s diagnostic taxonomy and the concrete payload types used across IR, codegen, profiling, optimization remarks, and source-manager-originated errors.

Important symbols/configuration: `DiagnosticSeverity` and `DiagnosticKind` define the global classification space, including a plugin extension range via `getNextAvailablePluginDiagnosticKind()`. `DiagnosticInfo` is the polymorphic base with immutable kind/severity and a pure virtual `print()`. Large families include generic diagnostics, location-aware diagnostics (`DiagnosticInfoWithLocationBase`), optimization remarks (`DiagnosticInfoOptimizationBase` and IR-specific subclasses), parser/instrumentation/unsupported/misexpect/dontcall diagnostics, and C binding wrappers via `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`.

Dependencies/integration: deeply tied to `Function`, `Instruction`, `Module`, debug metadata (`DebugLoc`, `DIFile`, `DISubprogram`, `MDNode`), `SourceMgr`, PGO/sample profile data, and the remark streaming/printer infrastructure. Optimization remarks here are what pass pipelines emit and what handlers/printers consume.

Risks: many classes store `const Twine &` or other referenced objects without copying; lifetime must outlive the diagnostic object. Plugin kind allocation is dynamic, so stable cross-plugin numeric IDs are not implied. Kind mismatches are easy to introduce in subclasses; e.g. `classof()` relies entirely on the declared enum values.

Study notes: focus on the layering. `DiagnosticInfoOptimizationBase` is the most structurally important piece: it carries pass name, remark name, hotness, serialized arguments, verbosity flags, and the `operator<<` streaming API used by passes. The location abstraction (`DiagnosticLocation`) is also a key bridge from IR debug info to user-facing messages.
