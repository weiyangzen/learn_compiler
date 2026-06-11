# Research: sources/llvm-project/clang/test/SemaCXX/vector-no-lax.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/vector-no-lax.cpp`
Purpose: verifies that `-flax-vector-conversions=none` disables implicit same-width vector conversions even for arithmetic like `b += a`. Symbols are minimal (`vUInt32`, `vSInt32`, `foo`), making this a focused check on truncation-oriented diagnostics. Integration role: negative counterpart to permissive vector-conversion tests; study note is that signedness-only differences still diagnose when lax conversions are off.
