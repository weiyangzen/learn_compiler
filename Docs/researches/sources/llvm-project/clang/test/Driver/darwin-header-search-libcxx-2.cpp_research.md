# Research: sources/llvm-project/clang/test/Driver/darwin-header-search-libcxx-2.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-header-search-libcxx-2.cpp`
- Purpose: tests Darwin libc++ header search precedence among executable-adjacent install paths, symlink-relative paths, and sysroot paths.
- Important config: copied static `clang`, symlinked launch paths, `-stdlib=libc++`, custom sysroots with/without `usr/include/c++/v1`, and checks for precedence `(1) symlink-adjacent > (2) toolchain-adjacent > (3) sysroot`.
- Integration role: driver header discovery policy for libc++ on Darwin.
- Risks/study notes: highly path-layout-sensitive; this is the clearest visible source for libc++ include precedence when the compiler binary is relocated or symlinked.
