# Research: sources/llvm-project/libc/include/llvm-libc-types/double_t.h

## Purpose
- Defines the LLVM libc public type fragment `double_t`.
- This header is a leaf or near-leaf ABI declaration consumed by generated public headers and by neighboring type definitions.

## Important APIs/Data Structures
- `double_t` aliases `__LLVM_LIBC_DOUBLE_T`.
- Local macro definitions: `__LLVM_LIBC_DOUBLE_T` = `double`, `__LLVM_LIBC_DOUBLE_T` = `double`, `__LLVM_LIBC_DOUBLE_T` = `long double`.

## Control Flow
- There is no executable runtime control flow; the file contributes declarations at preprocessing and compile time.
- Preprocessor control points include: `#if !defined(__FLT_EVAL_METHOD__) || __FLT_EVAL_METHOD__ == 0`, `#elif __FLT_EVAL_METHOD__ == 1`, `#elif __FLT_EVAL_METHOD__ == 2`, `#else`, `#endif`.
- Compilation exposes the typedef or record directly behind the include guard.

## Dependencies
- Uses only C declarations and preprocessor guards; there is no linked object-code dependency.

## Integration Points
- Included by generated LLVM libc public headers through YAML `types` entries or by adjacent type fragments.
- Consumers usually include a public libc header rather than this internal type fragment directly.

## Risks
- Changing size, signedness, alignment, or field order can break source compatibility or binary ABI for public libc headers.
- Conditional branches must expose compatible declarations on every supported target; missing branches can make generated headers unusable.

## Test/Build Signals
- A successful LLVM libc header build or install step should compile this fragment through the generated public headers.
- Compile-only tests that include the relevant public header are the first signal for missing includes, bad guards, or syntax errors.
- ABI-sensitive changes should be paired with size/alignment/static-assert coverage or target-specific compile checks.
- Conditional declarations need build coverage on the target configurations named by the preprocessor branches.
