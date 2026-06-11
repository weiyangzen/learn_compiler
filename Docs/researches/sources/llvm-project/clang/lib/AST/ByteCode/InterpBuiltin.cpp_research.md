# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpBuiltin.cpp

Source group: `group-004824-70062f9e57e2`
Grouped report: `Docs/researches/groups/group-004824-70062f9e57e2_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpBuiltin.cpp`
- Purpose: implements constexpr-VM handling for Clang builtins inside `clang::interp`. The file converts stack operands to VM values, evaluates many builtin families, performs diagnostics for non-constexpr/invalid cases, and writes results back to the interpreter stack or memory. It also contains supporting logic for `offsetof`, three-way-comparison field writes, and composite-memory copy used by builtin memory operations.

- Important symbols:
  - `InterpretBuiltin(...)`: central dispatcher from `BuiltinID` to per-builtin evaluators. It first checks `BuiltinInfo.isConstantEvaluated(BuiltinID)` and then switches across generic C/C++ builtins, atomics/alignment/object-size builtins, allocator builtins, and a very large X86 intrinsic set.
  - Stack/value helpers: `discard`, `popToUInt64`, `popToAPSInt`, `pushInteger`, `assignIntegral`, `getElemType`, `isReadable`. These normalize interpreter stack values across primitive widths, APInt-backed integers, pointers, and booleans.
  - Diagnostics/helpers: `diagnoseNonConstexprBuiltin`, `convertDoubleToFloatStrict`, `convertBoolVectorToInt`, `evaluateBuiltinObjectSize`, `computePointerOffset`, `computeFullDescSize`.
  - Memory/object helpers: `interp__builtin_memcpy`, `interp__builtin_memcmp`, `interp__builtin_memchr`, `copyComposite`, `copyRecord`, `DoMemcpy`, `zeroAll`.
  - Allocation/lifetime helpers: `interp__builtin_operator_new`, `interp__builtin_operator_delete`, `interp__builtin_infer_alloc_token`, `interp__builtin_is_within_lifetime`.
  - Vector/intrinsic frameworks: `interp__builtin_elementwise_int_unaryop`, `interp__builtin_elementwise_int_binop`, `interp__builtin_elementwise_fp_binop`, `interp__builtin_elementwise_triop`, `interp__builtin_ia32_shuffle_generic`, plus many X86-specific evaluators layered on those abstractions.

- Dependencies/configuration visible here:
  - Relies heavily on interpreter runtime types such as `InterpState`, `InterpStack`, `Pointer`, `Descriptor`, `Record`, `Program`, `Floating`, `Boolean`, `IntegralAP`, and type-classification macros like `TYPE_SWITCH` / `INT_TYPE_SWITCH`.
  - Uses AST/semantic services from `ASTContext`, `TargetInfo`, `BuiltinInfo`, record layout APIs, `QualType`, `CallExpr`, `OffsetOfExpr`, and diagnostics.
  - Target-sensitive behavior is explicit in several places: wchar size checks, max atomic inline width, target float semantics, NaN-2008 mode, endianness in `memcmp`, pointer-auth string discriminator hashing, and many `clang::X86` builtin IDs.
  - Language options affect behavior for diagnostics and semantics, e.g. C++11/C++20 branches, strict flexible array handling, alloc token mode/max, and FP constrained/rounding settings.

- Integration role:
  - This file is the builtin execution layer for the bytecode interpreter: bytecode/expression evaluation reaches it when a constexpr-evaluable builtin call must be simulated.
  - It bridges AST-level builtin declarations and VM-level storage/layout rules, including live-range checking (`CheckLive`, `CheckLoad`, `CheckRange`, `CheckMutable`, `CheckDummy`) before reads/writes.
  - The large dispatcher also acts as the feature boundary for “which builtins the interpreter currently supports”; unsupported or dynamically-dependent cases fall back to `Invalid(...)` or emit constexpr diagnostics.

- Risks / tricky areas:
  - Very large switch-based surface area: easy to miss new builtin IDs or introduce inconsistent semantics between similar cases.
  - Semantics are target- and mode-sensitive; examples include strict float narrowing, legacy NaN encoding, constrained FP rounding, wide-char sizing, endian byte swapping, atomic lock-free rules, and allocator form matching.
  - Pointer/object-size reasoning is subtle: `evaluateBuiltinObjectSize`, flexible-array handling, base-class stripping, array expansion, one-past-end, and dummy/integral/null pointers all have special paths.
  - Memory builtins intentionally reject many cases: incomplete types, non-trivially-copyable elements, type punning, overlap for `memcpy`, and unsupported element sizes. These checks are correctness-critical for constexpr safety.
  - Vector/X86 intrinsics frequently reinterpret masks/immediates/lane widths manually; off-by-lane or bit-extraction mistakes would be hard to notice without targeted tests.
  - `copyRecord`/`copyComposite` must preserve initialization/activation state, especially for unions and nested records; that logic is easy to regress.

- Study notes:
  - Read this file in layers: first the generic helpers, then `InterpretBuiltin`, then grouped builtin families (`string/memory`, `float classification`, `overflow/carry`, `alignment/object size`, `allocator/lifetime`, `vector/X86`).
  - The repeated pattern is: pop VM operands in reverse call order, validate liveness/range/type constraints, compute via `APInt`/`APFloat`, then push/store result using `pushInteger`, `Floating`, or pointer writes.
  - For maintenance, the abstraction helpers matter more than individual intrinsic bodies; many X86 cases are thin wrappers around generic elementwise/shuffle combinators.
  - `InterpretOffsetOf`, `SetThreeWayComparisonField`, and `DoMemcpy` are not builtin dispatchers but shared interpreter support placed here because they depend on the same pointer/layout/value machinery.
