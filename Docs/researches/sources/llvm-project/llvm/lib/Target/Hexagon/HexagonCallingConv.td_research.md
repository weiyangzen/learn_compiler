# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCallingConv.td

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCallingConv.td`
- Purpose: TableGen specification of Hexagon calling conventions for arguments and returns, including legacy, current, and HVX variants.
- Important symbols/config:
  - Custom predicate `CCIfStateVarArgAndArgVarArg` exists because musl-style handling requires checking both `State.isVarArg()` and per-argument vararg marking.
  - `CC_HexagonStack` defines stack fallback layouts for 32-bit and 64-bit scalar/vector aggregates.
  - `CC_Hexagon_Legacy` vs `CC_Hexagon` differ notably in `byval` alignment (`8,8` vs `8,1`) and added boolean-vector promotions (`v2i1/v4i1/v8i1`) in the newer convention.
  - `RetCC_Hexagon` and HVX-specific `CC_Hexagon_HVX` / `RetCC_Hexagon_HVX` cover scalar and vector register assignment.
- Dependencies:
  - Depends on TableGen CC machinery such as `CCIfType`, `CCAssignToReg`, `CCAssignToStack`, `CCPromoteToType`, `CCBitConvertToType`, `CCDelegateTo`, and Hexagon subtarget predicates for HVX width mode.
- Integration role:
  - Encodes ABI register/stack allocation policy consumed by generated calling-convention lowering code.
  - HVX conventions layer on top of base `CC_Hexagon`/`RetCC_Hexagon` via delegation.
- Risks:
  - Small declarative changes here alter ABI behavior broadly.
  - The musl vararg special case is subtle; the custom predicate exists specifically because stock `CCIfArgVarArg` was insufficient.
  - There is a visible likely typo/inconsistency in one HVX128 stack rule using `v64bf16` where neighboring rules use `v128bf16`.
- Study notes:
  - Read top-to-bottom as priority rules: first matching action wins, and fallback is usually `CCDelegateTo<CC_HexagonStack>`.
