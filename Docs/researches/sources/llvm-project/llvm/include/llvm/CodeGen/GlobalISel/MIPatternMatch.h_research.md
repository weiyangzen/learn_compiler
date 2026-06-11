# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/MIPatternMatch.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/MIPatternMatch.h`
- Purpose: provides a pattern-matching DSL for SSA `MachineInstr`/virtual-register graphs, analogous to IR pattern matching but specialized for GlobalISel MIR.
- Important symbols: top-level `mi_match` overloads; register-use wrappers `m_OneUse`, `m_OneNonDBGUse`; constant matchers `m_ICst`, `m_ICstOrSplat`, `m_GCst`, `m_GFCst`, `m_GFCstOrSplat`, `m_SpecificICst`, `m_SpecificICstSplat`; bind/deferred helpers `m_Reg`, `m_MInstr`, `m_Type`, `m_DeferredReg`, `m_DeferredType`; combinators `m_all_of`, `m_any_of`; opcode-specific matchers like `m_GAdd`, `m_GMul`, `m_GICmp`, `m_GSelect`, `m_GBitcast`, `m_Copy`, `m_Neg`, `m_Not`.
- Dependencies: `GenericMachineInstrs`, `Utils.h` constant-extraction helpers, `MachineRegisterInfo`, `TargetOpcodes`, `APInt`, floating-point mode/types, and IR compare predicate enums.
- Integration role: used by GlobalISel combines and analyses to recognize MIR idioms without hand-written opcode/operand chains. The matchers operate over registers or instructions and can inspect defs through `MRI`.
- Risks: matching assumes specific generic opcode forms and operand counts. Deferred bind semantics are order-sensitive; comments explicitly warn that commutative alternate matching must still evaluate left subpatterns before right. Some matchers mutate stored requested values by extending bitwidth for comparison.
- Study notes: the file splits cleanly into primitives, composition helpers, bind/deferred state, and opcode families. The most valuable parts for study are the constant helpers and the generic binary/unary/compare templates that all specialized matchers build on.
