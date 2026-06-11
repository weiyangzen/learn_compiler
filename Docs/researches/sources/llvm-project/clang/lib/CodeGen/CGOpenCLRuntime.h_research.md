# Research: sources/llvm-project/clang/lib/CodeGen/CGOpenCLRuntime.h

Source group: `group-004883-6976c1480344`
Grouped report: `Docs/researches/groups/group-004883-6976c1480344_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGOpenCLRuntime.h`
- **Purpose:** Declares the base OpenCL runtime/codegen helper interface and its cached state.
- **Important symbols/configuration:** `CGOpenCLRuntime` stores `CGM`, cached `PipeTy`/`SamplerTy`, and `EnqueuedBlockMap`. `EnqueuedBlockInfo` bundles the emitted block invoke function, wrapper-kernel handle, first kernel argument, and block argument type. Public APIs expose OpenCL type conversion, pipe metadata queries, generic pointer construction, and enqueued-block bookkeeping.
- **Dependencies:** Uses Clang AST `Expr`/`Type`, LLVM `DenseMap`, IR `Type`/`Value`, and forward declarations for `BlockExpr`, `VarDecl`, `CodeGenFunction`, and `CodeGenModule`.
- **Integration role:** This header defines the reusable OpenCL-specific layer that other codegen paths can call when lowering pipes, samplers, local storage, and enqueued blocks. It is narrower than `CGObjCRuntime`: more helper/cache oriented than full runtime abstraction.
- **Risks:** The cache is keyed by raw `const Expr *`, so correctness depends on AST identity and consistent use of the same canonical block expression. There is no explicit invalidation/reset logic shown here; state lifetime is therefore tied to the owning `CGOpenCLRuntime` instance.
- **Study notes:** The private `getPointerType` underpins multiple fallback paths by deriving the target address space from the AST type. The enqueued-block API is split into “record during normal block emission” and “emit wrapper later,” which is the key mental model for reading the `.cpp` implementation.
