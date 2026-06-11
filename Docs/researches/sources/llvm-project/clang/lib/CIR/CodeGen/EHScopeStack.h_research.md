# Research: sources/llvm-project/clang/lib/CIR/CodeGen/EHScopeStack.h

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/EHScopeStack.h`
- Purpose: declares the cleanup/exception-scope stack abstraction used by CIR function codegen.
- Important symbols: `CleanupKind`, `EHScopeStack`, `stable_iterator`, nested polymorphic `Cleanup` base class and `Cleanup::Flags`, stack APIs like `pushCleanup`, `pushCleanupWithExtra`, `pushCopyOfCleanup`, `popCleanup`, `requiresCatchOrCleanup`, `stable_begin/end`, `find`.
- Core behavior: maintains a custom-allocated scope stack with stable depth references, separately tracking innermost normal cleanup and EH scope. Cleanups are POD-like polymorphic objects whose `emit` is invoked later.
- Dependencies: `CIRGenFunction`, CIR dialect include, LLVM `SmallVector`, `std::memcpy`.
- Integration role: core infrastructure for `CIRGenCleanup.cpp` and any code path needing deferred destruction or unwinding semantics.
- Risks: manual buffer management and POD-like cleanup-copying are delicate. Correctness depends on size/alignment discipline and on the “vtable pointer copied by memcpy” assumption stated in comments.
- Study notes: the header exposes interface and invariants but not iteration/storage details. Read alongside `CIRGenCleanup.cpp/.h` for actual stack layout and cleanup execution order.
