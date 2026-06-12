# Research: sources/llvm-project/libc/include/math.yaml

## Purpose
- Describes the generated public-header contract for `math.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.
- Uses `math.h.def` as the concrete header template that receives generated public API declarations.

## Important APIs/Data Structures
- Types named by this header spec include: `float_t`, `double_t`, `float128`.
- Function declarations include: `acos`, `acosf`, `acosf16`, `acoshf`, `acoshf16`, `acospif16`, `asin`, `asinf`, `asinf16`, `asinhf`, `asinhf16`, `asinpi`, `asinpif`, `asinpif16`, `atan`, `atan2`, `atan2f`, `atan2l`, `atan2f128`, `atanf`, `atanf16`, `atanhf`, `atanhf16`, `atanpif16`, `canonicalize`, `canonicalizef`, `canonicalizef128`, `canonicalizef16`, `canonicalizel`, `cbrt`.
- Conditional declarations include `acosf16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `acoshf16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `acospif16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `asinf16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `asinhf16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `asinpif16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `atan2f128` guarded by `LIBC_TYPES_HAS_FLOAT128`; `atanf16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `atanhf16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `atanpif16` guarded by `LIBC_TYPES_HAS_FLOAT16`; `canonicalizef128` guarded by `LIBC_TYPES_HAS_FLOAT128`; `canonicalizef16` guarded by `LIBC_TYPES_HAS_FLOAT16`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Header template dependency: `math.h.def`.
- Named type entries resolve to matching files under the LLVM libc type include directory during generation.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `math.h` public interface rather than a private implementation file.
- Links the libc API surface to type fragments in `llvm-libc-types` and macro fragments in `llvm-libc-macros`.
- Downstream tests and builds exercise it by generating headers and compiling code that includes the resulting public header.

## Risks
- A misspelled type, macro, guard, or function signature can generate an installed header that fails to compile or silently diverges from the C/POSIX ABI.
- Because this is declarative data, schema drift is easy to miss until the header-generation step runs.
- Conditional declarations must match feature-test and target support; incorrect guards can expose unsupported APIs.

## Test/Build Signals
- Useful signals are successful libc header generation, syntax-checking of the generated header, and compile tests that include it from C and C++ translation units.
- ABI-sensitive entries should be checked by tests that use the declared types and call prototypes, not just by YAML parsing.
- Changes in this file should be validated with the LLVM libc build target that regenerates or installs public headers.
