# Research: sources/llvm-project/llvm/lib/CodeGen/PseudoSourceValue.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PseudoSourceValue.cpp`
- Purpose: implements pseudo source values used by machine memory operands to model special memory locations like stack, GOT, jump tables, constant pools, fixed stack slots, and call entries.
- Important symbols/config: `PseudoSourceValue`, `FixedStackPseudoSourceValue`, `CallEntryPseudoSourceValue`, `GlobalValuePseudoSourceValue`, `ExternalSymbolPseudoSourceValue`, and `PseudoSourceValueManager`. `PSVNames` defines the printable built-in kinds; `AddressSpace` is target-derived per pseudo-source kind.
- Dependencies/integration: interacts with `MachineFrameInfo` for immutability/alias/spill-slot queries and with `TargetMachine` for pseudo-source address spaces. `PseudoSourceValueManager` memoizes per-frame-index and per-symbol instances.
- Risks/study notes: base-class `isConstant`/`isAliased` only recognize a narrow set of kinds and `llvm_unreachable` on unknown ones, so target custom kinds must override correctly; fixed-stack aliasing behavior depends on `MachineFrameInfo` precision, especially for spill slots vs aliased/immutable objects.
