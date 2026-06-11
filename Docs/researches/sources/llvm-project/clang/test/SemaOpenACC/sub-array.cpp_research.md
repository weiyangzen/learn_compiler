# Research: sources/llvm-project/clang/test/SemaOpenACC/sub-array.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/sub-array.cpp`
Purpose: semantic validation for OpenACC sub-array bounds/lengths and base types. Important symbols: `Incomplete`, `NotConvertible`, `CorrectConvert`, `FuncPtrTyArray`, template `Templ<...>`. Dependencies: `-fopenacc -verify`. Integration role: fixes rules for integer-convertible bounds, inferred lengths, VLA warnings, constant out-of-range detection, incomplete/void/function element rejection, and “base must be array or pointer”. Risks: constant-eval wording and unsigned wraparound diagnostics (`4294967295`) are easy to perturb. Study notes: key distinction is between compile-time known arrays, unknown-bound arrays/VLAs, and raw pointers where omitted length cannot be inferred.
