# Research: sources/llvm-project/clang/test/Driver/fsanitize.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize.c`
Purpose: large common driver regression suite for `-fsanitize=*` parsing, target support, mutual exclusion, and cc1/linker forwarding. Important coverage includes sanitizer incompatibility diagnostics, last-flag-wins behavior for `-f(no-)sanitize-*` suboptions, target-specific enable/disable rules, runtime library insertion on PS4/PS5/Fuchsia-like targets, and ABI/config flags such as HWASan ABI, MSan track-origins, ASan field padding, TSan instrumentation toggles, and pointer compare/subtract coupling to ASan. Dependencies/integration: pure LIT `RUN:` lines using `%clang`/`%clang_cl` and `FileCheck`; this file exercises Driver option plumbing rather than sanitizer runtime code. Risks/study notes: very broad and regex-heavy, so failures can be noisy and ordering-sensitive; when studying driver behavior, map each block to `Options.td` parsing plus target/toolchain sanitizer capability tables.
