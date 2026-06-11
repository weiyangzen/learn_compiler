# Research: sources/llvm-project/clang/lib/CodeGen/ABIInfoImpl.h

Source group: `group-004871-98a980fd7fe0`
Grouped report: `Docs/researches/groups/group-004871-98a980fd7fe0_research.md`

## `sources/llvm-project/clang/lib/CodeGen/ABIInfoImpl.h`
Purpose: declares shared ABI-lowering helpers used by Clang IRGen, especially for return/argument classification, `va_arg` lowering, record passing, and structural emptiness/single-element queries.

Important symbols/configuration:
- `DefaultABIInfo : ABIInfo` is the fallback ABI model; it classifies args/results, fills `CGFunctionInfo`, and emits `va_arg`.
- `emitVoidPtrDirectVAArg` / `emitVoidPtrVAArg` encode the common “`void*` slot array” varargs ABI, with knobs for slot size, over-alignment, and big-endian right-adjustment.
- `getRecordArgABI`, `classifyReturnType`, `useFirstFieldIfTransparentUnion` are ABI policy helpers reused by target ABIs.
- `isEmptyField*`, `isEmptyRecord*`, `isSingleElementStruct`, `isSIMDVectorType`, `isRecordWithSIMDVectorType` are layout-sensitive predicates that feed calling convention/layout decisions.

Dependencies:
- Built on `ABIInfo`, `CGCXXABI`, `CGFunctionInfo`, `CodeGenFunction`, `ASTContext`, `QualType`, and LLVM IR types/blocks/values.
- Strongly coupled to AST record layout and C++ ABI policy.

Integration role:
- This is the declaration hub that target-specific ABI implementations depend on for common logic, especially around aggregates, transparent unions, and varargs stack slot handling.

Risks:
- ABI correctness is highly sensitive to subtle layout rules (`[[no_unique_address]]`, flexible arrays, transparent unions, endian slot adjustment).
- Many helpers are policy-heavy; a wrong emptiness/single-element classification can silently miscompile calls.

Study notes:
- Read alongside the `.cpp` definitions and target ABI subclasses.
- Follow the varargs helpers first; they expose the most reusable ABI mechanics in this header.
