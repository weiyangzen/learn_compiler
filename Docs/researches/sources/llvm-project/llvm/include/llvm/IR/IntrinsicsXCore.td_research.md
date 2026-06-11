# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsXCore.td

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsXCore.td`
- Purpose: TableGen declaration set for XCore target intrinsics under the `llvm.xcore.` prefix. This is source-of-truth input for generated intrinsic IDs, signatures, and some Clang builtin mappings.
- Important symbols/configuration:
  - `let TargetPrefix = "xcore"` scopes every intrinsic name.
  - Misc intrinsics include `int_xcore_bitrev`, CRC ops, sign/zero extension helpers, processor-state accessors like `getps`/`setps`, and status register ops.
  - Resource/thread/event families model XCore hardware resources with many `llvm_anyptr_ty` operands and `NoCapture<ArgIndex<...>>` attributes.
  - Only a few are explicitly marked memory-free/read-only, e.g. `IntrNoMem` and `int_xcore_waitevent` uses `IntrReadMem`; absence of flags is semantically important for optimizer behavior.
  - `ClangBuiltin<"...">` ties selected intrinsics to frontend builtins such as `__builtin_bitrev` and `__builtin_getid`.
- Dependencies: Relies on LLVM TableGen intrinsic schema (`Intrinsic<...>`, LLVM type aliases, attributes like `IntrNoMem`, `NoCapture`), and downstream codegen/frontend consumers generated from `.td`.
- Integration role: Bridges Clang/XCore builtins and LLVM IR intrinsic calls, and gives XCore backend/codegen a stable ABI-like intrinsic surface.
- Risks:
  - Missing or overly weak/strong memory-effect annotations can miscompile optimizations.
  - `llvm_anyptr_ty` keeps signatures generic but weakens type precision.
  - Backend/frontend must stay synchronized with these names and operand shapes.
- Study notes: Group by hardware domain: misc ops, resource/channel ops, events, threads. Check generated intrinsic enums/declarations and XCore lowering to see which map 1:1 to instructions.
