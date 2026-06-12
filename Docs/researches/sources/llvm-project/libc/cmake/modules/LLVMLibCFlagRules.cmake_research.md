# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCFlagRules.cmake

## Purpose
This module implements libc's flag-expansion system for generating target variants with and without optimization flags inherited through dependencies.

## Important APIs/Data Structures
Important functions are `extract_flag_modifier()`, `remove_duplicated_flags()`, `get_flags_from_dep_list()`, `get_fq_dep_list_without_flag()`, `check_flag()`, `expand_flags_for_target()`, and `add_target_with_flags()`. It defines special flags `FMA_OPT`, `ROUND_OPT`, `EXPLICIT_SIMD_OPT`, and `MISC_MATH_BASIC_OPS_OPT`.

## Control Flow
Target creation gathers flags from explicit arguments and dependencies, handles modifiers `__NO` and `__ONLY`, removes duplicates, skips unavailable flag expansions, recursively generates regular and `.__NO_<FLAG>` target variants, rewrites dependencies to no-flag variants where needed, and sets default skip booleans based on architecture/CPU support.

## Dependencies
It depends on target-name helper functions from broader libc CMake rules, `SHOW_INTERMEDIATE_OBJECTS`, CPU feature variables, architecture/OS booleans, and libc config variables such as `LIBC_CONF_TIME_64BIT`.

## Integration Points
The compile-option rules consume flag names to add actual compiler options, while target rules use this file to build optimized and fallback implementation variants.

## Risks
Flag inheritance is subtle: dependency flags can generate additional no-flag targets and modifier semantics change target count. Incorrect skip settings can either omit required optimized-only targets or build unsupported code paths.

## Test/Build Signals
CMake with `SHOW_INTERMEDIATE_OBJECTS` or `SHOW_INTERMEDIATE_OBJECTS=DEPS` shows generated variants and inherited flags. Successful optimized/fallback target builds validate expansion behavior.
