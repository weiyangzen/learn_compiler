# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PseudoSourceValue.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PseudoSourceValue.h`
- Purpose: machine-level alias-analysis abstraction for non-IR memory sources such as stack, GOT, constant pool, jump tables, fixed stack objects, and call entries.
- Important symbols: base `PseudoSourceValue` with `PSVKind`, address space, `isConstant/isAliased/mayAlias`, `printCustom`; derived `FixedStackPseudoSourceValue`, `CallEntryPseudoSourceValue`, `GlobalValuePseudoSourceValue`, `ExternalSymbolPseudoSourceValue`; stream operator.
- Dependencies: `MachineFrameInfo`, `MachineMemOperand`, `TargetMachine`, `GlobalValue`, MIR formatter.
- Integration role: lets machine memory operands describe aliasing/const-ness for backend-only memory locations not naturally modeled as LLVM IR `Value`s.
- Risks: alias semantics are class-specific and target-sensitive via constructor/address space; misuse can perturb machine alias analysis and scheduling.
- Study notes: the kind hierarchy maps directly to backend memory categories; `FixedStack` is the only built-in kind carrying extra payload.
