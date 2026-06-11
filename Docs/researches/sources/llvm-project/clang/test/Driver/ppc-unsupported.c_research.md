# Research: sources/llvm-project/clang/test/Driver/ppc-unsupported.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-unsupported.c`
Negative test for explicitly unsupported PPC options such as `-maix-struct-return`, `-msvr4-struct-return`, `-mabi=quadword-atomics`, and `-msave-reg-params` on shown targets. Integration role is to keep driver diagnostics honest rather than silently accepting ignored options.
