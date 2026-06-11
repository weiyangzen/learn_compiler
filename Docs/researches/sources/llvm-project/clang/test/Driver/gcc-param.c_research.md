# Research: sources/llvm-project/clang/test/Driver/gcc-param.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/gcc-param.c`
Purpose: smoke test that GCC-style `--param ssp-buffer-size=1` is accepted in a link-style invocation under `-Werror`. It has no `FileCheck`; success is the assertion. Integration role: compatibility coverage for forwarded GCC params. Risk/study note: because it is silent-on-success, failures can be less descriptive.
