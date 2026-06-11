# Research: sources/llvm-project/clang/test/Sema/constant-builtins-2.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constant-builtins-2.c`
Purpose: huge compile-time builtin folding test covering floating classification, NaN/Inf constructors, signbit/comparison predicates, bit operations, byte swaps, bitreverse/rotate, absolute value, and constant-expression errors on undefined inputs. It relies on many array-size assertions and `_Static_assert`.
Important symbols/config: globals `g0`..`h43`, macros `LESS/EQUAL/UNORDERED`, and the `clz*`, `ctz*`, `popcount*`, `parity*`, `bitreverse*`, `rotate*`, `abs*` families. Integration role: primary Sema/evaluator contract for builtin constant folding across scalar integer, floating, `_BitInt`, and optional `__float128` types. Risks/study notes: extremely broad and brittle; zero-input CLZ/CTZ and overflowing ABS are deliberate error cases, while many newer generic builtins (`*g`) stress type-checking paths.
