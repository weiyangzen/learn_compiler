# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDARuntime.cpp

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCUDARuntime.cpp`
Purpose: base CUDA kernel call emission shared by runtime implementations.

Important symbols/configuration:
- `CIRGenCUDARuntime::emitCUDAKernelCallExpr` is the only implementation here.
- It emits `expr->getConfig()` as a boolean guard via `emitIfOnBoolExpr`; if true, it emits the actual callee and call, otherwise it yields without calling.

Dependencies:
- `CIRGenCUDARuntime.h`
- `CIRGenFunction`
- `clang::CUDAKernelCallExpr`
- CIR yield op

Integration role:
- Provides the generic AST-to-CIR behavior for a CUDA kernel call expression, leaving runtime-specific stub generation to subclasses.
- Encodes launch gating through the config expression instead of calling unconditionally.

Risks:
- Very thin abstraction; almost all runtime behavior lives elsewhere.
- Returns `RValue::get(nullptr)`, so callers must treat kernel launches as non-value-producing statements.
- Behavior depends on `emitIfOnBoolExpr` semantics, which are not shown here.

Study notes:
- This file is best read as the AST hook, not the runtime implementation.
- The interesting missing link is how `expr->getConfig()` is lowered and how that interacts with stub generation in the NV runtime file.
