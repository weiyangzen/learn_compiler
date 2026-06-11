# Research: sources/llvm-project/llvm/include/llvm/IR/FunctionProperties.def

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/FunctionProperties.def`
Purpose: X-macro inventory of function metrics/properties used elsewhere to generate enums, storage, or reporting code.

Important symbols/configuration: defines `FUNCTION_PROPERTY` and optional `DETAILED_FUNCTION_PROPERTY` expansions for counts such as basic blocks, conditional reachability, uses, direct calls, loads/stores, loop depth, instruction totals, block size buckets, operand class counts, CFG edge counts, branch/switch counts, intrinsic/call categories, and return-type categories.

Dependencies/integration: meant to be included by code that provides the macro expansions. This keeps the property list centralized.

Risks: no include guard by design; consumers must define macros correctly and expect repeated inclusion. Names become part of generated code contracts, so renames ripple outward.

Study notes: this file is not implementation, but it gives a concise picture of what LLVM considers interesting function-shape features for analytics or heuristics.
