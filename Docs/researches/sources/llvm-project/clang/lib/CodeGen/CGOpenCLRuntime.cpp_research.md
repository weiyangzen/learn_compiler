# Research: sources/llvm-project/clang/lib/CodeGen/CGOpenCLRuntime.cpp

Source group: `group-004883-6976c1480344`
Grouped report: `Docs/researches/groups/group-004883-6976c1480344_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenCLRuntime.cpp`
- **Purpose:** Base implementation for OpenCL-specific codegen helpers: address-space-aware type lowering, pipe/sampler support, local variable emission, and OpenCL 2.0 enqueued block handling.
- **Important symbols/configuration:** `EmitWorkGroupLocalVarDecl` lowers work-group local vars as internal globals. `convertOpenCLSpecificType`, `getPointerType`, `getPipeType`, `getSamplerType`, and `getGenericVoidPointerType` translate OpenCL-specific AST types into LLVM IR types with target address spaces. `getPipeElemSize`/`getPipeElemAlign` synthesize implicit `i32` constants for pipe builtins. `recordBlockInfo`, `getInvokeFunction`, and `emitOpenCLEnqueuedBlock` track block literals and lazily create wrapper kernels via target hooks.
- **Dependencies:** Relies on `CodeGenFunction`, `CodeGenModule`, `TargetCodeGenInfo`, OpenCL AST types (`PipeType`), block expressions, LLVM pointer/type APIs, and target hook `createEnqueuedBlockKernel`.
- **Integration role:** This file bridges generic codegen with target-specific OpenCL lowering. It defers special type translations to target codegen info when available, otherwise falls back to address-space-qualified pointers. For blocks, it preserves information gathered during ordinary block emission so later enqueue builtins can synthesize kernel wrappers.
- **Risks:** `getPipeType` shadows the member `PipeTy` with a local variable in the target-query branch, so target-provided pipe types are returned but not cached; the fallback path caches only pointer lowering. `getBlockExpr` assumes the expression chain ultimately resolves to a `BlockExpr`; invalid shapes end in `cast<BlockExpr>` failure. `getInvokeFunction` indexes the map directly, so callers must ensure block info was recorded first.
- **Study notes:** The block-tracing helper intentionally chases through `IgnoreCasts()` and `DeclRefExpr` initializers because OpenCL block variables are implicitly `const` and may be referenced indirectly. Wrapper kernel generation is memoized through `KernelHandle` to avoid regenerating the same outlined kernel.
