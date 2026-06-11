# Research: sources/llvm-project/clang/test/Driver/preserve-uselistorder.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/preserve-uselistorder.c`
Checks when LLVM use-list order preservation is requested. It verifies `-emit-llvm-bc` plus `-emit-llvm-uselists` for non-LTO Darwin bitcode emission, but absence of the latter under `-flto`; integration role is precise bitcode-generation policy. Risk is subtle because it depends on backend/bitcode consumer expectations.
