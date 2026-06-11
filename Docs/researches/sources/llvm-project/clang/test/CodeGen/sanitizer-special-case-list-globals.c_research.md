# Research: sources/llvm-project/clang/test/CodeGen/sanitizer-special-case-list-globals.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitizer-special-case-list-globals.c`
Purpose: verifies sanitizer ignorelist sectioning for global variables across ASan, HWASan, MemTag globals, kernel-address, and non-applicable modes. Important symbols are globals `always_ignored`, `hwasan_ignored`, `asan_ignored`, `memtag_ignored`, and `never_ignored`; checks compare emitted `no_sanitize_address`, `no_sanitize_hwaddress`, and `sanitize_memtag` attributes. Dependencies are an external ignorelist file named in `RUN` lines and multiple sanitizer modes/triples; integration role is global-annotation selection by sanitizer-specific ignorelist groups. Risk/study notes: global handling differs by sanitizer, especially HWASan reordering and KHWASan’s lack of global instrumentation.
