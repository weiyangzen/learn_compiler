# Research: sources/llvm-project/llvm/include/llvm/Support/JSON.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/JSON.h`
Purpose: core LLVM JSON model, parser/serializer, typed conversion helpers, and streaming writer. Important symbols: `json::Value` tagged union over null/bool/number/string/array/object; `json::Object` and `json::Array`; ADL-based `fromJSON`/`toJSON`; `Path`/`Path::Root` for structural error reporting; `ObjectMapper` for object decoding; `parse()`; `json::OStream` for incremental emission. Dependencies are LLVM containers/utilities (`DenseMap`, `SmallVector`, `Error`, `raw_ostream`, `FormatVariadic`) plus UTF-8 validation helpers. Integration role: this is foundational for LSP, mustache data, and any protocol/config layer that needs structured interchange without pulling in external JSON libs. Risks/study notes: `Value(StringRef)` and some object key paths may keep references rather than owning storage, so lifetime matters; invalid UTF-8 asserts in debug and is repaired in release paths; `OStream` is efficient but debug-assert-based for correctness, so malformed sequencing is UB in release; number handling distinguishes `int64_t`, `uint64_t`, and `double`, which matters for exactness.
