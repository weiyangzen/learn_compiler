# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/compilation.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/compilation.py`
Implements compiler-call recognition and compile-command decomposition for C/C++ family tools. Core symbols are `split_command`, `classify_source`, `compiler_language`, the compiler-name regex set, and the interception-specific `IGNORED_FLAGS`. Dependencies are only stdlib `re`, `os`, and `collections`, making this a shared low-level parser for both interception and analysis. Integration role: interception uses it to decide which exec traces become compilation database entries; analysis wrappers use it to decide whether a wrapped invocation should trigger analysis. Risks: option parsing is intentionally shallow and positional, so unusual compiler syntaxes or response files are invisible here; source detection is extension-based unless `-x` is later handled elsewhere. Study notes: `split_command` rejects preprocess-only and dependency-generation actions early, and deliberately strips linker-ish flags to canonicalize compile DB entries.
