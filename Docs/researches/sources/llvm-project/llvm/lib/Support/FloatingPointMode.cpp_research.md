# Research: sources/llvm-project/llvm/lib/Support/FloatingPointMode.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/FloatingPointMode.cpp`
- Purpose/integration: utilities over `FPClassTest` bitmasks plus printing/comparison helpers for floating-point class analysis.
- Key symbols/deps/risks/study notes: `fneg()`, `inverse_fabs()`, and `unknown_sign()` remap class bits; `operator<<` prints canonical/aliased names using the ordered `NoFPClassName` table; `DenormalFPEnv::print()` formats default/F32 denormal modes; `cannotOrderStrictlyGreater*` and symmetric wrappers reason about ordering impossibility by examining extremal class bits. These routines assume the enum bit layout/order matches numeric comparisons, so changes to `FPClassTest` encoding would be high-risk.
