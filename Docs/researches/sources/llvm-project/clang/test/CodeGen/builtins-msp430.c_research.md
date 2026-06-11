# Research: sources/llvm-project/clang/test/CodeGen/builtins-msp430.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-msp430.c`
- Purpose: target-specific sanity test for `__builtin_flt_rounds()` on MSP430.
- Important setup: requires `msp430-registered-target`; run line emits LLVM IR for `msp430-unknown-unknown`.
- Important symbols: `test_builtin_flt_rounds()` expects `__builtin_flt_rounds()` to become `@llvm.get.rounding()`, then truncate to `i16` before return.
- Dependencies/integration: ties generic floating-rounding builtin lowering to MSP430 ABI return width expectations.
- Risks/study notes: the function returns `int`, but the check explicitly expects a truncated `i16` return path, so this is really testing MSP430 integer ABI shaping as much as builtin lowering.
