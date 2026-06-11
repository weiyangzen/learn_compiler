# Research: sources/llvm-project/llvm/lib/IR/AbstractCallSite.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/IR/AbstractCallSite.cpp`
- Purpose: implements `AbstractCallSite`, a unifying wrapper over direct calls, indirect calls, and callback-style call sites described by `!callback` metadata.
- Important symbols:
  - statistics counters: direct/callback creation and invalidation reasons.
  - `AbstractCallSite::getCallbackUses`: scans callee `LLVMContext::MD_callback` metadata and maps callback-callee argument indices to `Use*`s on a `CallBase`.
  - `AbstractCallSite::AbstractCallSite(const Use *U)`: main classifier/decoder.
    - resolves through single-use cast `ConstantExpr` wrappers;
    - treats callee uses as direct call sites;
    - rejects unknown callees or missing callback metadata;
    - finds metadata entry matching the used callback operand;
    - builds `CI.ParameterEncoding` from signed 64-bit metadata operands;
    - appends variadic passthrough arguments when metadata vararg flag is set.
- Dependencies: LLVM `CallBase`, metadata APIs, constants, and `Statistic`.
- Integration role: centralizes callback metadata interpretation so analyses/transforms can reason about indirect callback invocation sites with the same interface as normal calls.
- Risks:
  - metadata format assumptions are enforced mostly with `assert`, so malformed metadata is a debug-time failure rather than graceful recovery;
  - only specific constant-expression wrapper cases are peeled;
  - invalidation paths set `CB = nullptr`, so callers must check validity before use.
- Study notes:
  - the constructor distinguishes “direct/indirect call site” vs “callback broker call site” by first checking whether the queried `Use` is the callee operand itself.
  - callback parameter encoding uses signed indices and reserves the last metadata operand as a vararg-expansion flag for variadic broker functions.
