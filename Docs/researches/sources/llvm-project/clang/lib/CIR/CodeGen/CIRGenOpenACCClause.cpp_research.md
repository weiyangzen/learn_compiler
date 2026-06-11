# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCClause.cpp

Source group: `group-004864-4f471a122538`
Grouped report: `Docs/researches/groups/group-004864-4f471a122538_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenACCClause.cpp`
Purpose: template-based visitor that lowers OpenACC clauses into MLIR OpenACC ops/attributes for compute, loop, data, update, atomic, and combined constructs.

Important symbols/configuration:
- `OpenACCClauseCIREmitter<OpTy>`: main clause visitor parameterized by target op type.
- `CombinedConstructClauseInfo`: bundles compute op + `mlir::acc::LoopOp` for combined directives and enables clause dispatch via `applyToLoopOp` / `applyToComputeOp`.
- Clause state:
  - `lastDeviceTypeValues` tracks active `device_type` modifiers that alter later clause attachments.
  - `hasAsyncClause` and `dataOperands` support post-pass propagation of async attrs to generated data-entry/exit ops.
- Data helpers:
  - `addDataOperand` overloads create entry/exit data ops around clause operands and wire them into the parent operation.
  - `updateDataOperandAsyncValues` patches data ops after all clauses are seen.
- Visitor coverage includes scheduling/configuration clauses (`num_workers`, `vector_length`, `num_gangs`, `wait`, `async`, `if`, `device_num`, `default_async`), loop mapping clauses (`seq`, `auto`, `independent`, `collapse`, `tile`, `worker`, `vector`, `gang`), and data/privatization/reduction clauses.

Dependencies:
- OpenACC AST clause classes and modifier enums.
- `CIRGenFunction` OpenACC helpers, recipe builders, C++ ABI helper includes.
- MLIR OpenACC ops and Arith constants.
- `convertOpenACCModifiers` / `decodeDeviceType` from `CIRGenOpenACCHelpers.h`.

Integration role:
- This is the clause-to-IR translation layer for OpenACC directives once the enclosing operation already exists.
- It coordinates with recipe generation for `private`, `firstprivate`, and `reduction`, so it sits at the boundary between directive structure and data-lifetime semantics.

Risks:
- Heavy template/`if constexpr` dispatch means adding a new clause/op combination requires touching many validity matrices.
- Combined-construct behavior is encoded manually; applying a clause to loop vs compute op is easy to get wrong.
- Async propagation is order-sensitive: it relies on storing generated data ops and later patching them from the parent operation.
- Several branches end in `llvm_unreachable`, so semantic mismatches between parser/sema and codegen can hard-fail.

Study notes:
- Read the helper methods before the visitor methods.
- Group clauses mentally by destination: parent op attrs, loop attrs, generated data ops, or recipe ops.
