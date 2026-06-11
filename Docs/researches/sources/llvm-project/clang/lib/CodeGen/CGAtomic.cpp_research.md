# Research: sources/llvm-project/clang/lib/CodeGen/CGAtomic.cpp

Source group: `group-004871-98a980fd7fe0`
Grouped report: `Docs/researches/groups/group-004871-98a980fd7fe0_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGAtomic.cpp`
Purpose: emits LLVM IR for Clang atomic expressions, atomic loads/stores/CAS/update loops, and libcall fallbacks for unsupported sizes/layouts.

Important symbols/configuration:
- `AtomicInfo` is the core helper object: it normalizes the target lvalue, computes atomic/value size and alignment, tracks evaluation kind, decides inline vs libcall, and converts between atomic-layout memory and user-visible values.
- It handles simple atomics, bit-fields, vector elements, and ext-vector elements, including padding-aware temporaries and zero-initialization requirements.
- `EmitAtomicExpr` is the frontend dispatcher for all `AtomicExpr` variants; it decodes operands/order/scope, diagnoses misalignment/oversize, selects libcall vs inline IR, and handles dynamic ordering/scope with CFG switches.
- `emitAtomicCmpXchg*`, `EmitAtomicOp`, `EmitPostAtomicMinMax` implement compare-exchange and atomicrmw families.
- `EmitAtomicLoad`, `EmitAtomicStore`, `EmitAtomicCompareExchange`, `EmitAtomicUpdate`, `EmitAtomicInit` are `CodeGenFunction` entrypoints used elsewhere in IRGen.

Dependencies:
- Heavy use of `CodeGenFunction`, `CodeGenModule`, `LValue`, `RValue`, `AggValueSlot`, `ASTContext`, `TargetInfo`, LLVM atomics (`LoadInst`, `StoreInst`, `AtomicCmpXchgInst`, `AtomicRMWInst`), and `DataLayout`.

Integration role:
- This is the atomic lowering engine for C11/C++ atomics, GNU `__atomic*`, OpenCL/HIP scoped atomics, and `/volatile:ms` inline-atomic behavior.

Risks:
- Correctness depends on exact size/alignment/layout normalization, especially for padded atomics and bit-fields.
- Dynamic ordering/scope paths duplicate CFG for each legal case; easy place for missing cases or undefined-behavior fallbacks.
- Large or non-power-of-two atomics deliberately force libcalls; backend/frontend split must match LLVM atomic libcall ABI.
- Casting through integer types for non-integer atomics is subtle, especially cmpxchg and floating-point cases.

Study notes:
- Read `AtomicInfo` first; almost every public routine is a thin strategy wrapper around it.
- Separate three cases while studying: simple inline IR, frontend libcalls, and non-simple lvalues lowered via CAS loops.
- Watch the distinction between atomic object layout and exposed value layout; much of the complexity exists to bridge that gap.
