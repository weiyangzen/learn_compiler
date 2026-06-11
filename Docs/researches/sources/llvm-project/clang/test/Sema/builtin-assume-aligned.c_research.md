# Research: sources/llvm-project/clang/test/Sema/builtin-assume-aligned.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-assume-aligned.c`
Purpose: broad test for `__builtin_assume_aligned` and `assume_aligned` attribute. Important coverage includes valid 2/3-arg uses, power-of-two and constant-integer checks, size_t-width-dependent warning thresholds, function-pointer acceptance/rejection, array decay, attribute applicability to pointer-returning functions only, and attribute arity rules. Integration role: defines both expression builtin and declaration attribute contracts.
