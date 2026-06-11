# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sme-atts.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-sme-atts.cpp`
Purpose: validates mangling of SME function type attributes and caller attributes. Important symbols are the synthetic `__SME_ATTRS` encodings carrying streaming-mode, ZA/ZT0 in/out/preserve state, and agnostic markers, plus caller attributes like `__arm_locally_streaming`. Integration role is name mangling for attributed function pointers and attributed functions; risk is attribute loss or unstable numeric encodings in the mangled type payload.
