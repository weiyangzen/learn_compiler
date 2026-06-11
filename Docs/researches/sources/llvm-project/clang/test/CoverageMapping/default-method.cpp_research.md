# Research: sources/llvm-project/clang/test/CoverageMapping/default-method.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/default-method.cpp`
- Purpose: Checks coverage mapping for an explicitly defaulted out-of-class copy assignment operator.
- Important symbols/config: `PR39822::foo &foo::operator=(foo &) = default;`.
- Dependencies/integration/risk: Defaulted special members can be synthesized oddly; this ensures they still get a sensible mapping when defined out of line.
