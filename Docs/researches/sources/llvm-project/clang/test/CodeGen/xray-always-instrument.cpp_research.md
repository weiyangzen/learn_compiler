# Research: sources/llvm-project/clang/test/CodeGen/xray-always-instrument.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-always-instrument.cpp`
Attribute-list file parsing regression: external allowlists should mark matching functions as `"xray-always"` unless overridden by source attribute `xray_never_instrument`. `foo`, `bar`, `baz` are minimal probes; integration role is merging CLI attr-list policy with source annotations.
