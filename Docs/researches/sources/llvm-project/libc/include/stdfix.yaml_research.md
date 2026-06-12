# Research: sources/llvm-project/libc/include/stdfix.yaml

## Purpose
- Describes the generated public-header contract for `stdfix.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.
- Uses `stdfix.h.def` as the concrete header template that receives generated public API declarations.

## Important APIs/Data Structures
- Macros exported or re-exported include: `absfx`, `countlsfx`, `roundfx`.
- Types named by this header spec include: `int_hk_t`, `int_hr_t`, `int_k_t`, `int_lk_t`, `int_lr_t`, `int_r_t`, `uint_uhk_t`, `uint_uhr_t`, `uint_uk_t`, `uint_ulk_t`, `uint_ulr_t`, `uint_ur_t`.
- Function declarations include: `abshk`, `abshr`, `absk`, `abslk`, `abslr`, `absr`, `exphk`, `expk`, `hrbits`, `uhrbits`, `rbits`, `urbits`, `lrbits`, `ulrbits`, `hkbits`, `uhkbits`, `kbits`, `ukbits`, `lkbits`, `ulkbits`, `bitshr`, `bitsuhr`, `bitsr`, `bitsur`, `bitslr`, `bitsulr`, `bitshk`, `bitsuhk`, `bitsk`, `bitsuk`.
- Conditional declarations include `abshk` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `abshr` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `absk` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `abslk` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `abslr` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `absr` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `exphk` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `expk` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `hrbits` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `uhrbits` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `rbits` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`; `urbits` guarded by `LIBC_COMPILER_HAS_FIXED_POINT`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Header template dependency: `stdfix.h.def`.
- Macro provider headers: `stdfix-macros.h`.
- Named type entries resolve to matching files under the LLVM libc type include directory during generation.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `stdfix.h` public interface rather than a private implementation file.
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
