# Research: sources/llvm-project/llvm/lib/CodeGen/MIRParser/MIRParser.cpp

Source group: `group-006287-6d672c74e40d`
Grouped report: `Docs/researches/groups/group-006287-6d672c74e40d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRParser/MIRParser.cpp`
Top-level MIR file parser that combines optional embedded LLVM IR parsing with YAML machine-function deserialization and machine-function initialization. `MIRParserImpl` owns the `SourceMgr`, YAML input stream, shared IR slot mapping, optional reusable per-target parse state, and diagnostic translation between YAML/block-scalar locations and MI-string-relative diagnostics.

Important symbols/configuration:
- `parseIRModule` handles the first YAML document specially: either block-scalar LLVM IR via `parseAssembly`, or dummy/no-IR mode.
- `parseMachineFunctions` iterates remaining YAML documents and dispatches `parseMachineFunction`.
- `initializeMachineFunction` is the orchestration point: set machine-function flags/properties, parse register info, constants, machine metadata, MBB definitions, frame info, jump tables, instructions, target-specific `MachineFuncInfo`, reserved regs, computed properties, call-site info, called globals, prefetch targets, debug-value tracking, and final verifier.
- Helper initializers cover stack/frame objects, jump tables, callee-saved info, debug attachments, machine metadata forward refs, and source-range-aware parsing of MBB/register/metadata snippets embedded in YAML fields.
- `computeFunctionProperties` recomputes structural properties (`NoPHIs`, `IsSSA`, `NoVRegs`, fake uses, tied-op rewrite status) and checks conflicts against YAML-declared properties.

Dependencies span YAML traits/mappings, LLVM IR parsing, `MachineModuleInfo`, `MachineFunctionAnalysis`, target machine hooks, and the lower-level MI parser. Integration role is the ingestion layer for `.mir` files: it reconstructs `Module` and `MachineFunction` state from serialized YAML plus instruction text.

Risks/study notes:
- Initialization order is critical: MBBs must exist before frame/jump-table/instruction parsing; target state is reused across functions but reset when subtarget changes.
- Diagnostics are carefully remapped from embedded block scalars and inline MI strings; bugs here can make MIR authoring/debugging much harder even when parsing logic is correct.
- `initializePrefetchTargets` is invoked twice in `initializeMachineFunction`; that is visible in this file and worth checking when studying behavior changes.
- Dummy-function mode (`NoLLVMIR`) is intentionally lossy: it enables MIR-only files, but only with synthesized trivial IR functions.
