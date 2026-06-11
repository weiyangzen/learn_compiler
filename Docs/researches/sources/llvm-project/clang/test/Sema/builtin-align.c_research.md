# Research: sources/llvm-project/clang/test/Sema/builtin-align.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-align.c`
Purpose: semantic test for `__builtin_align_up`, `__builtin_align_down`, and `__builtin_is_aligned`. Important coverage includes first/second argument typing, ignored-result warnings, result type preservation/decay, constant-evaluated alignment constraints, range/power-of-two checks, and invalid function/function-pointer operands. Integration role: defines these builtins’ type rules and constexpr behavior; study note: same source is reused via macros to check both pointer/integer-returning and `_Bool` forms.
