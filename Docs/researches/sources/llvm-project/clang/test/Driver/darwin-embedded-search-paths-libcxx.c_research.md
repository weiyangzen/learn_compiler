# Research: sources/llvm-project/clang/test/Driver/darwin-embedded-search-paths-libcxx.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-embedded-search-paths-libcxx.c`
- Purpose: checks default header search paths for the MachO embedded driver variant when default libc++ is enabled.
- Important config: `arm64-apple-none-macho`, SDK-rooted `usr/local/include` and `usr/include`, optional libc++ `include/c++/v1`, absence of framework paths, and explicit embedded override paths via `-nostdlibinc`.
- Integration role: header-search policy test for embedded MachO, distinct from normal Darwin driver behavior.
- Risks/study notes: key takeaway is “no framework search paths” and special handling of alternate embedded include roots.
