# Research: sources/llvm-project/llvm/lib/Remarks/YAMLRemarkParser.h

Source group: `group-006377-66f4f940a0ff`
Grouped report: `Docs/researches/groups/group-006377-66f4f940a0ff_research.md`

## `sources/llvm-project/llvm/lib/Remarks/YAMLRemarkParser.h`
Purpose: declares `YAMLParseError`, `YAMLRemarkParser`, and metadata-aware factory creation. Important members are stored parser state (`LastErrorMessage`, `SourceMgr`, `yaml::Stream`, iterator, `SeparateBuf`) and protected parsing helpers for scalars, debug locations, and arguments.

Dependencies: YAML parser, memory buffers, remark model/parser base classes, and LLVM `Error`. Integration role: header counterpart to the YAML parser implementation, exposing the C++ parser type and factory entrypoint. Study note: the parser is output-focused in sibling serializer code, but this parser is fully manual rather than YAMLTraits-based.
