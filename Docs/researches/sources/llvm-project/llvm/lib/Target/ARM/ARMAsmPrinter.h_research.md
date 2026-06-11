# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMAsmPrinter.h

Source group: `group-006471-1cb104625987`
Grouped report: `Docs/researches/groups/group-006471-1cb104625987_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMAsmPrinter.h`
Purpose: declares the ARM-specific `AsmPrinter` subclass and its ARM-only state/helpers.

Important symbols/configuration:
- Class `ARMAsmPrinter : public AsmPrinter`.
- Persistent per-function/module state:
  - `AFI`, `MCP`, `InConstantPool`, `ThumbIndirectPads`, `OptimizationGoals`.
  - `PromotedGlobals` and `EmittedPromotedGlobalLabels` for constant-pool-promoted globals/debug-info compatibility.
- Overridden hooks:
  - asm/file/function emission: `emitInstruction`, `runOnMachineFunction`, `emitFunctionEntryLabel`, `emitFunctionBodyEnd`, `emitStartOfAsmFile`, `emitEndOfAsmFile`.
  - inline-asm printing: `PrintSymbolOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `emitInlineAsmEnd`.
  - constant pool / globals / aliases / ctor emission: `emitMachineConstantPoolValue`, `emitGlobalVariable`, `emitGlobalAlias`, `emitXXStructor`.
  - debug info helper `getISAEncoding`.
- ARM-specific helpers:
  - jump-table emitters, `GetCPISymbol`, `GetARMJTIPICJumpTableLabel`, `GetARMGVSymbol`, `emitCMSEVeneerAlias`.
  - XRay lowering, KCFI lowering, `EmitUnwindingInstruction`, `emitAttributes`.
- `emitConstantPool()` is intentionally a no-op because ARM emits constant pools manually.

Dependencies:
- Inherits from `llvm/CodeGen/AsmPrinter.h`.
- Depends on LLVM target machine types and ARM forward declarations.

Integration role:
- Defines the API surface implemented in `ARMAsmPrinter.cpp`.
- The private state explains why the `.cpp` code tracks cross-instruction and cross-function context, especially for constant pools, Thumb call pads, and ABI attribute synthesis.

Risks:
- Stateful members such as `InConstantPool` and `OptimizationGoals` require strict lifecycle discipline.
- `PromotedGlobals` spanning multiple `runOnMachineFunction` invocations means late emission must stay coherent with earlier function analysis.
- `getISAEncoding()` uses triple/subarch heuristics for Mach-O DWARF ISA tagging; mistakes here would be externally visible in debug info.

Study notes:
- Use this header as the structural map before reading the implementation.
- The most informative fields are the stateful caches/sets; they point directly to the tricky parts of the printer implementation.
