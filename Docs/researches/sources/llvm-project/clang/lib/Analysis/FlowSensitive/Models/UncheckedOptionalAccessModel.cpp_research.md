# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/Models/UncheckedOptionalAccessModel.cpp

Source group: `group-004846-d120b45cec9a`
Grouped report: `Docs/researches/groups/group-004846-d120b45cec9a_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Models/UncheckedOptionalAccessModel.cpp`
- Purpose: models optional-like APIs and diagnoses unwraps (`value`, `*`, `->`) not proven safe by dataflow facts.
- Important symbols: extensive AST matchers for supported optional families (`std`, `absl`, `base`, `folly`, Bloomberg types); helpers like `getHasValue`, `setHasValue`, `transferUnwrapCall`, `transferValueOrImpl`, `handleConstMemberCall`, `transferSwap`, `evaluateEquality`; `buildTransferMatchSwitch`, `buildDiagnoseMatchSwitch`.
- Dependencies: heavy use of AST matchers, CFG match switch, `Environment`, `RecordOps`, smart-pointer accessor caching, synthetic fields, and boolean formulas. Synthetic fields introduced in the constructor are `"value"` and `"has_value"` for optionals, plus `"success"` for `testing::AssertionResult`.
- Integration role: this is both a transfer model and diagnoser. It tracks optional engagement, propagates it through construction/assignment/comparison/accessor patterns, and reports source ranges for unsafe unwraps.
- Risks/study notes: precision relies on many targeted heuristics and library spellings. Comments call out AST limitations, bool/integer modeling quirks, and matcher efficiency concerns. Const/non-const member caching invalidation is critical to avoid stale value flow. Good study path: start from `buildTransferMatchSwitch()` and map each matcher to the helper that mutates `"has_value"`.
