# Research: sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcalls.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/RuntimeLibcalls.h`

Purpose: target-aware interface for identifying, enabling, naming, and typing runtime libcalls that LLVM may emit.

Important symbols/configuration:
- TableGen-generated enums `RTLIB::Libcall` and `RTLIB::LibcallImpl` come from `RuntimeLibcalls.inc`.
- Iteration helpers `libcalls()` and `libcall_impls()` expose enum ranges.
- `RTLIB::LibcallImplBitset` tracks available implementations for a module.
- Main stateful object is `RTLIB::RuntimeLibcallsInfo`, which can be built from a `Triple` plus ABI/runtime knobs or from a `Module`.
- Availability and lookup APIs:
  - `isAvailable`, `setAvailable`, `getNumAvailableLibcallImpls`
  - `lookupLibcallImplName`
  - `getSupportedLibcallImpl`
  - `getLibcallImplName`
  - `getLibcallFromImpl`
- ABI/lowering details:
  - per-impl calling convention via `setLibcallImplCallingConv` / `getLibcallImplCallingConv`
  - `getFunctionTy(...)` returns `FunctionType*` plus `AttributeList`
  - `hasVectorMaskArgument` flags masked-vector signatures.
- Internal platform policy helpers cover Darwin feature availability, AEABI detection, AAPCS ABI, `sincos`, `exp10`, memset patterns, etc.

Dependencies:
- IR and pass-manager headers (`Module`, `FunctionType`, `AttributeList`, `PreservedAnalyses`).
- Target and ABI configuration types: `Triple`, `ExceptionHandling`, `FloatABI`, `EABI`, `VectorLibrary`, `CallingConv`.
- Uses generated tables for names and implementation mappings.

Integration role:
- This is the central contract between generic IR/codegen lowering and target-specific runtime support.
- It decides which abstract operations can lower to which concrete runtime symbol names under the active target/ABI environment.

Risks:
- Function-name recognition and availability are separate concerns: a name may be known globally but unsupported for the current module.
- Multiple `LibcallImpl`s may share a name while differing semantically by target context; callers must not treat name lookup alone as enough.
- Signature completeness is not guaranteed; `getFunctionTy` may return `nullptr` for the function type when information is incomplete.
- Generated tables and target policy helpers make this layer sensitive to TableGen data consistency and target-version feature checks.

Study notes:
- The conceptual split between abstract `Libcall` and concrete `LibcallImpl` is the core design.
- Availability is module/target-dependent, but name tables are global and generated.
- Read this header as analysis/lowering metadata, not as the actual emission logic.
