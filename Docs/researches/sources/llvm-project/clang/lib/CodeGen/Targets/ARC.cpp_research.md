# Research: sources/llvm-project/clang/lib/CodeGen/Targets/ARC.cpp

Source group: `group-004895-086a0e8b443e`
Grouped report: `Docs/researches/groups/group-004895-086a0e8b443e_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/ARC.cpp`
Purpose: implements ABI classification for the ARC target, using an 8-register argument passing model with explicit register-state tracking.

Important symbols/configuration:
- `ARCABIInfo : DefaultABIInfo` with nested `CCState { unsigned FreeRegs; }`.
- `computeInfo`: initializes `FreeRegs = 8`, classifies return and args, then decrements register budget via `updateState`.
- Indirect helpers:
  - `getIndirectByRef`: indirect, optionally `inreg` if a free register exists.
  - `getIndirectByValue`: byval indirect with minimum ABI stack alignment 4 bytes.
- `classifyArgumentType`:
  - honors C++ record ABI decisions first.
  - aggregates with flexible arrays are indirect-by-value.
  - empty records ignored.
  - aggregates otherwise coerced to a struct of `i32` chunks, direct-in-reg if enough registers remain.
  - wide `_BitInt` over 64 bits becomes indirect.
  - promotable integers become `Extend` or `ExtendInReg`; others `Direct` or `DirectInReg`.
- `classifyReturnType`:
  - complex types returned `DirectInReg`.
  - returns larger than 4 registers are indirect-by-ref.
  - otherwise falls back to `DefaultABIInfo`.
- `EmitVAArg`: simple `emitVoidPtrVAArg` with 4-byte slot size.
- `ARCTargetCodeGenInfo`: thin wrapper constructing `ARCABIInfo`.

Dependencies:
- `ABIInfoImpl.h`, `TargetInfo.h`, generic DefaultABIInfo behavior.

Integration role:
- Supplies ARC-specific calling convention classification through the shared `TargetCodeGenInfo`/`ABIInfo` interface.
- The register-budget bookkeeping is the distinguishing behavior versus the default ABI paths.

Risks:
- `updateState` must stay consistent with the actual ABIArgInfo produced; mismatches would desynchronize register allocation assumptions for later args.
- Aggregate coercion to `struct{i32,...}` changes IR shape deliberately; this is ABI-sensitive.
- Flexible-array and large `_BitInt` cases force indirect passing and are easy edge cases to miss in refactors.

Study notes:
- This is a compact example of a target ABI file where the core idea is register-budget accounting rather than complex target attributes.
- Read `computeInfo`, `updateState`, and `classifyArgumentType` together; they form one policy loop.
