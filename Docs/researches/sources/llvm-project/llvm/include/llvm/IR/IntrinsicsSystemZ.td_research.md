# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsSystemZ.td

Source group: `group-006213-240136ecd175`
Grouped report: `Docs/researches/groups/group-006213-240136ecd175_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsSystemZ.td`

Purpose: TableGen source for SystemZ-specific LLVM IR intrinsics. It defines reusable class/multiclass templates for common signature shapes, then instantiates target-prefixed `s390` intrinsics for transactional execution, vector facilities, floating-point control, and bit-manipulation instructions.

Important symbols/configuration:
- Signature templates such as `SystemZUnaryConv`, `SystemZBinaryConv`, `SystemZTernaryInt`, `SystemZQuaternaryIntCC` encode recurring operand/result shapes and attributes.
- `ClangBuiltin<"__builtin_s390_*">` and a few non-`s390` builtins like `__builtin_tend` bind Clang front-end builtins to LLVM intrinsics.
- `let TargetPrefix = "s390"` scopes generated intrinsic names to the backend target namespace.
- Attribute flags are ABI/codegen-relevant here: `IntrNoMem`, `IntrReadMem`, `IntrWriteMem`, `IntrArgMemOnly`, `IntrNoDuplicate`, `IntrNoReturn`, `Throws`, plus `ImmArg<ArgIndex<...>>` for immediate operands.
- Multiclasses such as `SystemZBinaryBHFG`, `SystemZCompareBHFG`, `SystemZTernaryExtBHF` expand one logical operation across multiple vector lane widths and element types.

Dependencies:
- Depends on LLVM TableGen intrinsic infrastructure: `Intrinsic`, `DefaultAttrsIntrinsic`, LLVM type aliases like `llvm_v16i8_ty`, `llvm_i128_ty`, `llvm_anyfloat_ty`, and builtin-binding support via `ClangBuiltin`.
- Implicitly consumed by LLVM intrinsic enumeration/codegen generation and by Clang builtin lowering for SystemZ.

Integration role:
- Central contract layer between Clang builtins, LLVM IR intrinsic IDs, and the SystemZ backend’s instruction selection/legalization.
- Encodes memory behavior and immediate-operand constraints that later optimization and instruction selection rely on.
- The vector sections mirror ISA facility groupings, so this file is effectively the backend-visible intrinsic surface for multiple SystemZ architectural extensions.

Risks:
- Repetition through multiclass expansion reduces boilerplate but makes accidental signature drift across variants easy to miss.
- `ImmArg` positions are critical; an off-by-one change would silently mis-model constant-only operands.
- Intrinsics returning `{value, cc}` pairs via extra `llvm_i32_ty` are semantically special; callers and lowering code must agree on condition-code packing.
- Mixed use of plain `Intrinsic` vs `DefaultAttrsIntrinsic` suggests attribute defaults matter for optimization correctness on memory-reading instructions.

Study notes:
- Read this as two layers: generic signature templates first, then concrete ISA-feature instantiations.
- The suffix conventions are meaningful: `b/h/f/g/q` track element/result width families; `s` often denotes condition-code-returning forms.
- The transactional-execution block is smaller and easier to anchor on before moving into the large vector section.
- For backend tracing, likely next stops would be SystemZ builtin lowering and instruction selection code, but those files are not in scope here.
