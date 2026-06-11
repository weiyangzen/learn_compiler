# Research: sources/llvm-project/clang/test/CodeGen/integer-overflow.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/integer-overflow.c`
Purpose: regression suite for signed-overflow semantics under default, `-fwrapv`, `-ftrapv`, sanitizer, and trap-handler modes. `test1` checks `add/sub/mul/neg`, preinc/predec, pointer increment, narrow signed-char/short behavior, and `__builtin_frame_address` non-instrumentation. Dependencies are multiple compile modes and `FileCheck` prefixes comparing `nsw`, plain ops, overflow intrinsics, and handler calls. Integration role: central coverage for frontend overflow policy decisions before optimization. Risk: pointer overflow is intentionally orthogonal (`-fwrapv-pointer`), and promotions for `char`/`short` avoid false overflow instrumentation.
