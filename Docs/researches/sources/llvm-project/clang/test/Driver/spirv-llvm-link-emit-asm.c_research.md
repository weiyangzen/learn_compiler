# Research: sources/llvm-project/clang/test/Driver/spirv-llvm-link-emit-asm.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/spirv-llvm-link-emit-asm.c`
Purpose: ensures `--target=spirv64 -emit-llvm -S` does not introduce an `llvm-link` step for multiple BC or source inputs. The important behavior is separate `.ll` outputs per input and absence of `SPIR-V::Linker` bindings; integration role is distinguishing “emit assembly/IR per TU” from link-time aggregation. Risk: driver phase folding could accidentally over-link these cases.
