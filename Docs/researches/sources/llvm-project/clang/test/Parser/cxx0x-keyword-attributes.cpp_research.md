# Research: sources/llvm-project/clang/test/Parser/cxx0x-keyword-attributes.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx0x-keyword-attributes.cpp`
- Purpose: same placement matrix as `cxx0x-attributes.cpp` but for keyword-style target attributes substituted via `sed` (`__arm_streaming` / `__arm_inout("za")`).
- Key items: `ATTR_USE` / `ATTR_NAME` placeholders, many declarations/statements/friends/base-specs.
- Role / risks / notes: ensures parser treats keyword attributes with the same placement restrictions as standard attributes while preserving target-specific diagnostics.
