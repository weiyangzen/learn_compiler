# Research: sources/llvm-project/clang/test/Driver/spirv-llvm-link.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/spirv-llvm-link.c`
Purpose: complementary test showing that `--target=spirv64 -emit-llvm` without `-S` does invoke `llvm-link`/`SPIR-V::Linker` for multiple BC or source inputs. It also checks a warning for unused linker flags under `-emit-llvm`; integration role is multi-input bitcode aggregation semantics for SPIR-V. Risk: pipeline changes could regress linker insertion or warning behavior.
