# Research: sources/llvm-project/clang/test/Driver/macos-apple-silicon-slice-link-libs-darwin-only.cpp

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/macos-apple-silicon-slice-link-libs-darwin-only.cpp`
Purpose: Darwin-host-only regression test showing arm64 macOS slices do not link old `crt1.10.6.o`, while x86_64 still does for the same deployment target. Integration role: preserves architecture-sensitive startup object selection on real Darwin systems. Risk: explicitly gated by `REQUIRES: system-darwin`.
