# Research: sources/llvm-project/clang/test/Driver/ir-exception-model.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/ir-exception-model.c`
Purpose: verifies exception model forwarding when compiling IR/LLVM input for wasm, including `-fwasm-exceptions` and raw `-Xclang -exception-model=*`. The important checks are plain cc1 arguments, even for invalid values like `arst`; integration role is driver passthrough rather than semantic validation. Study note: this intentionally asserts propagation, not acceptance.
