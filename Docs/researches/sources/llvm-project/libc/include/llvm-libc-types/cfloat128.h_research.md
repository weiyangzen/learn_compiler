# Research: sources/llvm-project/libc/include/llvm-libc-types/cfloat128.h

## Purpose
- Defines the LLVM libc public type fragment `cfloat128`.
- This header is a leaf or near-leaf ABI declaration consumed by generated public headers and by neighboring type definitions.

## Important APIs/Data Structures
- `cfloat128` aliases `_Complex __float128`.
- `cfloat128` aliases `_Complex long double`.
- `cfloat128` is a function type with signature fragment `__typeof__(_Complex __float128)`.

## Control Flow
- There is no executable runtime control flow; the file contributes declarations at preprocessing and compile time.
- Preprocessor control points include: `#ifdef LIBC_TYPES_HAS_CFLOAT128`, `#ifndef LIBC_TYPES_CFLOAT128_IS_COMPLEX_LONG_DOUBLE`, `#if defined(__GNUC__) && !defined(__clang__)`, `#else // ^^^ workaround / no workaround vvv`, `#endif // ^^^ no workaround ^^^`, `#else`, `#endif // LIBC_TYPES_CFLOAT128_IS_COMPLEX_LONG_DOUBLE`, `#endif // LIBC_TYPES_HAS_CFLOAT128`.
- Compilation first resolves included type fragments, then exposes this file's typedefs or records behind its include guard.

## Dependencies
- Includes `"../llvm-libc-macros/cfloat128-macros.h"` for referenced component types.
- Uses only C declarations and preprocessor guards; there is no linked object-code dependency.

## Integration Points
- Included by generated LLVM libc public headers through YAML `types` entries or by adjacent type fragments.
- Consumers usually include a public libc header rather than this internal type fragment directly.

## Risks
- Changing size, signedness, alignment, or field order can break source compatibility or binary ABI for public libc headers.
- Callback typedef signatures must stay exact because callers may store and invoke function pointers through these public types.
- Conditional branches must expose compatible declarations on every supported target; missing branches can make generated headers unusable.

## Test/Build Signals
- A successful LLVM libc header build or install step should compile this fragment through the generated public headers.
- Compile-only tests that include the relevant public header are the first signal for missing includes, bad guards, or syntax errors.
- ABI-sensitive changes should be paired with size/alignment/static-assert coverage or target-specific compile checks.
- Conditional declarations need build coverage on the target configurations named by the preprocessor branches.
