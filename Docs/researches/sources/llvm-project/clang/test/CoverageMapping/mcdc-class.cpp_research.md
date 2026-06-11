# Research: sources/llvm-project/clang/test/CoverageMapping/mcdc-class.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/mcdc-class.cpp`
- Purpose: MC/DC coverage test on class constructor and destructor bodies.
- Important symbols/config: `Value::Value`, `Value::~Value`, each with `value == ... || value == ...`.
- Dependencies/integration/risk: Shows MC/DC support is not limited to free functions; special-member bodies must also get decision metadata.
