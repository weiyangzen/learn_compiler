# Research: sources/llvm-project/clang/test/Driver/fsanitize-ignorelist.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-ignorelist.c`
Covers user and system sanitizer ignorelists: multiple `-fsanitize-ignorelist=` files, default resource-dir ignorelists for ASan/HWASan/UBSan/CFI, `-fno-sanitize-ignorelist` precedence, malformed-file diagnostics, missing-file errors, and suppression of ignorelist handling when no sanitizer is active. Integration is significant because it combines filesystem access, resource-dir conventions, dependency-file hygiene, and sanitizer selection.
