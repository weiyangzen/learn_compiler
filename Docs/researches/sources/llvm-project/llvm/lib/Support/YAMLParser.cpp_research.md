# Research: sources/llvm-project/llvm/lib/Support/YAMLParser.cpp

Source group: `group-006393-bcf7dc2a69c6`
Grouped report: `Docs/researches/groups/group-006393-bcf7dc2a69c6_research.md`

## `sources/llvm-project/llvm/lib/Support/YAMLParser.cpp`
- Purpose: full YAML tokenizer/parser implementation that builds LLVM YAML AST nodes (`Node`, `MappingNode`, `SequenceNode`, etc.) from input buffers.
- Important symbols/configuration: encoding detection (`getUnicodeEncoding`), UTF-8 helpers (`decodeUTF8`, `encodeUTF8`), token model (`Token`, `TokenKind`), `Scanner` state machine, `SimpleKey` tracking, public helpers `dumpTokens`, `scanTokens`, `escape`, `parseBool`, `Stream`, `Document`, and node parsing/value decoding methods.
- Dependencies: LLVM `SourceMgr`, `MemoryBuffer`, `SMLoc`, `BumpPtrAllocator`-style containers, Unicode helpers, `raw_ostream`; uses YAML grammar-driven scanner functions mirroring spec productions.
- Integration role: foundational parser used by `YAMLTraits` input machinery and any LLVM component needing YAML AST/token access.
- Risks: many parser behaviors are stateful and subtle: indentation stack, flow level, simple-key insertion, block-scalar chomping/folding, and multiline scalar normalization; some diagnostics/TODOs remain incomplete; `scanTag` contains an empty-body `if (...) ;` path that intentionally permits empty tags but is easy to misread.
- Study notes: parser preserves source ranges for diagnostics; aliases/anchors/tags are first parsed at AST level, then resolved later; block scalar scanning stores cooked value in `Token::Value`, unlike regular scalars which are decoded lazily.
