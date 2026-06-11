# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-string-literals.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-string-literals.cpp`
Purpose: very large MS ABI test for string-literal global naming across almost every 1-byte value, wide/UTF literal kinds, long literals, and boundary lengths. The globals are the test surface; no behavior matters except the emitted `??_C@...` symbol names and a note about `ConstantStringMap` reuse for equal data with different desired manglings. Integration role: locks literal-encoding tables and max-inline-data thresholds. Risk/study: deduplication can mask wrong names, and multiple character widths share similar payloads.
