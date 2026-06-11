# Research: sources/llvm-project/clang/include/clang/Basic/Builtins.td

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Builtins.td`
- Purpose: main TableGen database for target-independent builtins and library-recognized functions.
- Important symbols/configuration: reusable templates (`FPMathTemplate`, `SyncBuiltinsTemplate`, `IntBitUtilTemplate`, etc.), then a very large set of `def` entries spanning math/libc/libstdc++-style functions, atomics, GCC/MS extensions, Objective-C runtime hooks, OpenCL/CUDA/HLSL builtins, coroutines, pointer authentication, and constant-evaluation-aware builtins.
- Dependencies/integration: includes `BuiltinsBase.td`; generates builtin enums/info tables consumed by `Builtins.h` and likely parser/sema/codegen layers. `Spellings`, `Attributes`, `Prototype`, `Namespace`, `Header`, `Languages`, and alias flags are the essential schema fields.
- Risks: this is high-coupling declarative infrastructure. Attribute tags like `CustomTypeChecking`, `Constexpr`, `RequireDeclaration`, `FunctionWithBuiltinPrefix`, `NonNull<...>` must match downstream semantics exactly. There are explicit caveats in comments about type-width assumptions, incompatible signatures, and transitional duplication between builtin-prefixed and library forms.
- Study notes: the visible file shows Clang using one uniform schema for both true compiler intrinsics and “recognized library functions”. Language gating (`C23_LANG`, `HLSL_LANG`, `CUDA_LANG`, `ALL_MS_LANGUAGES`, etc.) is a major axis alongside target features and required headers.
