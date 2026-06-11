# Research: sources/llvm-project/clang/test/Sema/arm_acle.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm_acle.c`
Immediate-constness test for core Arm ACLE builtins from `<arm_acle.h>`. It checks barriers (`__dmb/__dsb/__isb`), saturating ops (`__ssat/__usat`), prefetch (`__pldx`), and debug (`__dbg`) all require compile-time constant control operands. Integration is builtin signature enforcement.
