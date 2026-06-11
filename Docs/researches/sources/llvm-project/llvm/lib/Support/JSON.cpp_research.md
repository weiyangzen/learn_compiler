# Research: sources/llvm-project/llvm/lib/Support/JSON.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/JSON.cpp`
- Purpose/integration: full JSON value model, parser, serializer, diagnostics, and formatting support for LLVM tools.
- Key symbols/deps/risks/study notes: `Object` and `Array` are convenience wrappers; `Value` manually manages a tagged union with custom copy/move/destroy logic; `Path`/`Path::Root` build contextual validation errors; `Parser` is a recursive-descent parser with UTF-8 validation, explicit number parsing to `int64_t`/`uint64_t`/`double`, string escape handling, and lenient surrogate replacement with U+FFFD; `OStream` pretty-prints JSON with optional comments and stable object-key sorting. Main risks are manual lifetime management in `Value::moveFrom/destroy`, recursion depth on large inputs, and deliberate nonstandard output comments in diagnostic-print paths.
