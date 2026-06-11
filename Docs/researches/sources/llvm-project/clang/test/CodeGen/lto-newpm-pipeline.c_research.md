# Research: sources/llvm-project/clang/test/CodeGen/lto-newpm-pipeline.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/lto-newpm-pipeline.c`
Purpose: checks the new pass manager pre-link pipeline chosen by `-flto=full` versus `-flto=thin` at multiple optimization levels using `-fdebug-pass-manager`. The only code symbol is `Foo`, but the real content is the expected pass trace: full LTO at `-O0` ends with `BitcodeWriterPass`, thin LTO ends with `ThinLTOBitcodeWriterPass`, optimized full LTO currently includes `LoopVectorizePass`, and optimized thin LTO should not. Integration role: this guards Clang’s construction of LLVM pass pipelines for LTO modes. Study note: comments explicitly mark the full-LTO vectorizer expectation as provisional.
