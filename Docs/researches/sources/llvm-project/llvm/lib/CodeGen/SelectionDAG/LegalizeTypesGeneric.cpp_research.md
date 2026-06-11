# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeTypesGeneric.cpp

Source group: `group-006307-693a126414c5`
Grouped report: `Docs/researches/groups/group-006307-693a126414c5_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeTypesGeneric.cpp`
Purpose: shared legalization routines for cases where the precise source type class matters less than the structural transform: “expand into two equal halves” or “split into two parts”.

Important symbols/configuration:
- Generic expansion helpers:
  - `ExpandRes_MERGE_VALUES`, `ExpandRes_BITCAST`, `ExpandRes_BUILD_PAIR`, `ExpandRes_EXTRACT_ELEMENT`, `ExpandRes_EXTRACT_VECTOR_ELT`, `ExpandRes_NormalLoad`, `ExpandRes_VAARG`
  - `ExpandOp_BITCAST`, `ExpandOp_BUILD_VECTOR`, `ExpandOp_EXTRACT_ELEMENT`, `ExpandOp_FAKE_USE`, `ExpandOp_INSERT_VECTOR_ELT`, `ExpandOp_SCALAR_TO_VECTOR`, `ExpandOp_NormalStore`
- Generic splitting helpers:
  - `SplitRes_MERGE_VALUES`, `SplitRes_Select`, `SplitRes_SELECT_CC`, `SplitRes_UNDEF`, `SplitVecRes_AssertZext`, `SplitVecRes_AssertSext`, `SplitRes_FREEZE`, `SplitRes_ARITH_FENCE`
- `IntegerToVector()` recursively decomposes an integer into element-sized pieces for vector reconstruction.

Dependencies:
- Uses the core `DAGTypeLegalizer` services from the header: `GetExpandedOp`, `GetSplitOp`, `DisintegrateMERGE_VALUES`, `ReplaceValueWith`, `CreateStackTemporary`, `SplitInteger`, `GetScalarizedVector`, `GetWidenedVector`, etc.
- Depends on `DataLayout` and `TargetLowering::hasBigEndianPartOrdering()` for correct half ordering.

Integration role:
- This file provides reusable building blocks used by integer/float/vector legalization implementations, reducing duplication for common node shapes like bitcasts, loads/stores, selects, and `MERGE_VALUES`.

Risks:
- Endianness handling is subtle and differs between generic expansion and vector splitting; several routines explicitly swap `Lo/Hi` depending on `hasBigEndianPartOrdering()` or vector semantics.
- `ExpandRes_BITCAST()` has many special cases and a stack-store/load fallback; wrong type-action assumptions here can introduce illegal recursive transforms or misordered halves.
- `ExpandOp_FAKE_USE()` mutates the original node in place and synthesizes a second `FAKE_USE`; this is easy to overlook when tracing chains.

Study notes:
- `ExpandRes_BITCAST()` is the densest function here and a good study target because it shows how the legalizer bridges between softened floats, expanded integers/floats, split vectors, scalarized vectors, widened vectors, and final memory fallback.
- The comments precisely distinguish “expansion” (memory-order-sensitive equal halves) from “splitting” (two parts with no fixed memory-order assumption).
