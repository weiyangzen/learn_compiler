# Research: sources/llvm-project/libc/include/llvm-libc-types/float128.h

## Purpose
- Defines the LLVM libc public type fragment `float128`.
- This header is a leaf or near-leaf ABI declaration consumed by generated public headers and by neighboring type definitions.

## Important APIs/Data Structures
- `float128` aliases `_Float128`.
- `float128` aliases `__float128`.
- `float128` aliases `long double`.
- Local macro definitions: `LIBC_TYPES_HAS_FLOAT128` = `typedef _Float128 float128;`, `LIBC_TYPES_HAS_FLOAT128` = `typedef __float128 float128;`, `LIBC_TYPES_HAS_FLOAT128` = `typedef long double float128;`.

## Control Flow
- There is no executable runtime control flow; the file contributes declarations at preprocessing and compile time.
- Preprocessor control points include: `#if defined(__STDC_IEC_60559_BFP__) && !defined(__clang__) && \`, `#elif defined(__FLOAT128__) || defined(__SIZEOF_FLOAT128__)`, `#elif (LDBL_MANT_DIG == 113)`, `#endif`.
- Compilation first resolves included type fragments, then exposes this file's typedefs or records behind its include guard.

## Dependencies
- Includes `"../llvm-libc-macros/float-macros.h"` for referenced component types.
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
