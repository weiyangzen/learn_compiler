# Research: sources/llvm-project/llvm/include/llvm/Support/CSKYAttributeParser.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CSKYAttributeParser.h`
Declares `CSKYAttributeParser`, a compact ELF attribute parser specialized for CSKY attributes. Important symbols are the `DisplayHandler` dispatch table, per-attribute formatting helpers like `dspVersion`/`fpuABI`, and the overridden `handler`; dependencies are `CSKYAttributes.h` and `ELFAttrParserCompact.h`. Integration role is object-file inspection/pretty-printing for CSKY ELF metadata.
