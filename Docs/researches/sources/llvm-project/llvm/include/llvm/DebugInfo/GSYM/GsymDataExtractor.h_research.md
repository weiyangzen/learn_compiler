# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymDataExtractor.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymDataExtractor.h`
Adds GSYM-specific string-offset-width support on top of LLVM `DataExtractor`. Important pieces are stored `StringOffsetSize`, a parent-slicing constructor that preserves settings, and `getStringOffset` overloads for raw offset pointers and cursor-based parsing. It depends only on `DataExtractor`, and it is the common binary-read primitive used by every GSYM decode path. Risks/study notes: this class exists because GSYM versions differ on serialized string-offset width; parser bugs will cluster around using the wrong extractor width.
