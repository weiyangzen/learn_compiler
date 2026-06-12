# Research: sources/llvm-project/libc/include/stdbit.yaml

## Purpose
- Describes the generated public-header contract for `stdbit.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.
- Uses `stdbit.h.def` as the concrete header template that receives generated public API declarations.

## Important APIs/Data Structures
- Function declarations include: `stdc_bit_ceil_uc`, `stdc_bit_ceil_ui`, `stdc_bit_ceil_ul`, `stdc_bit_ceil_ull`, `stdc_bit_ceil_us`, `stdc_bit_floor_uc`, `stdc_bit_floor_ui`, `stdc_bit_floor_ul`, `stdc_bit_floor_ull`, `stdc_bit_floor_us`, `stdc_bit_width_uc`, `stdc_bit_width_ui`, `stdc_bit_width_ul`, `stdc_bit_width_ull`, `stdc_bit_width_us`, `stdc_count_ones_uc`, `stdc_count_ones_ui`, `stdc_count_ones_ul`, `stdc_count_ones_ull`, `stdc_count_ones_us`, `stdc_count_zeros_uc`, `stdc_count_zeros_ui`, `stdc_count_zeros_ul`, `stdc_count_zeros_ull`, `stdc_count_zeros_us`, `stdc_first_leading_one_uc`, `stdc_first_leading_one_ui`, `stdc_first_leading_one_ul`, `stdc_first_leading_one_ull`, `stdc_first_leading_one_us`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Header template dependency: `stdbit.h.def`.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `stdbit.h` public interface rather than a private implementation file.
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
