# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/MIF/MIFOps.cpp

## Purpose
`MIFOps.cpp` implements custom builders, parsers/printers, and verifiers for MIF dialect operations, primarily around coarray/team semantics and collective operations.

## Important APIs and Data Structures
- `hasAllocatableOrPointerComponent` recursively detects unsupported derived-type coarrays containing allocatable or pointer components.
- `mif::NumImagesOp`, `ThisImageOp`, `SyncImagesOp`, `CoBroadcastOp`, `CoMaxOp`, `CoMinOp`, `CoSumOp`, `ChangeTeamOp`, and `AllocCoarrayOp` have hand-written builder or verifier logic.
- `parseChangeTeamOpBody` and `printChangeTeamOpBody` define custom assembly handling for `mif.change_team` regions and require a `mif.end_team` terminator.
- Generated operation classes are included through `MIFOps.cpp.inc`.

## Control Flow
Operation builders normalize optional operands. `NumImagesOp` chooses `team_number` versus `team` based on whether the provided argument unwraps to an integer. `ThisImageOp` supplies overloads for forms with or without coarray/dim. `ChangeTeamOp` manually builds segmented operands and creates a body region.

Verifiers enforce Fortran coarray constraints. `NumImagesOp` rejects simultaneous `team` and `team_number`; `ThisImageOp` requires `dim` only with `coarray`; `SyncImagesOp` requires boxed scalar integer or rank-0/rank-1 boxed integer image sets. Collective operations check element types: `CoMaxOp`/`CoMinOp` accept integer, real, or character; `CoSumOp` accepts numeric integer, real, or complex. `CoBroadcastOp` rejects polymorphic `A` and marks polymorphic subobject support as TODO. `AllocCoarrayOp` rejects unsupported allocatable/pointer components via TODO and requires lower/upper cobounds arrays to contain `i64`.

## Dependencies
The file depends on MIF dialect/op headers, FIR attributes, FIR ops and types, HLFIR ops, MLIR pattern/matcher infrastructure, LLVM vectors, and generated MIF operation definitions.

## Integration Points
These verifiers are run when MIF operations are parsed, created, or transformed. Their type checks rely on FIR box, sequence, record, pointer, heap, character, integer, real, and complex predicates. MIF operations therefore sit between Fortran coarray semantics and later FIR/LLVM lowering.

## Risks
- Several unsupported semantic cases call `TODO`, which is intentionally fatal or diagnostic depending on the build path.
- Some verifiers assume operands have the expected box type before dyn-casting; malformed IR may assert or crash before a friendly diagnostic if TableGen constraints did not already enforce the type.
- The typo in the `ThisImageOp` diagnostic (`provied`) is user-visible.
- `hasAllocatableOrPointerComponent` recurses through record fields and depends on valid non-cyclic record composition.

## Test/Build Signals
Build depends on `MIFOpsIncGen` and the `MIFDialect` target links. Tests should cover invalid `num_images` operand combinations, invalid `this_image dim` usage, scalar and array `sync images` image sets, collective type restrictions, `change_team` parsing with missing terminators, and `alloc_coarray` cobounds element type failures.
