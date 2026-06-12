# Research: sources/llvm-project/libc/src/__support/FPUtil/CMakeLists.txt

## Purpose
Declares the FPUtil header-library build graph for libc's floating-point support layer.

## Important APIs/Data Structures
Defines targets such as `fenv_impl`, `rounding_mode`, `fp_bits`, `nearest_integer_operations`, `normal_float`, `division_and_remainder_operations`, `except_value_utils`, `sqrt`, `fma`, `multiply_add`, `polyeval`, `double_double`, `dyadic_float`, `basic_operations`, `comparison_operations`, `hypot`, `manipulation_functions`, `cast`, and `bfloat16`.

## Control Flow
CMake evaluates `add_header_library` blocks in order, assigning headers, dependency targets, flags like `FMA_OPT`/`ROUND_OPT`, and finally adding the `generic` subdirectory.

## Dependencies
Depends on LLVM libc's CMake functions such as `add_header_library` and target names from `libc.hdr.*` and `libc.src.__support.*`. Direct include/build references observed here: No direct includes in this file.

## Integration Points
Integrated directly into the LLVM libc build: target names here are consumed by math libraries, generic subdirectory targets, and architecture-specific FPUtil layers.

## Risks
Risk is build graph skew: missing dependencies may pass in aggregate builds but fail for isolated header libraries; wrong flags can disable intended hardware rounding/FMA paths.

## Test/Build Signals
Build signals are CMake configure/generate success, isolated header-library builds, and downstream math target builds that resolve every declared dependency.
