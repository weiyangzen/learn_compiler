# Research: sources/llvm-project/clang/test/Profile/c-mcdc-class.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-mcdc-class.cpp`
Purpose: tests MC/DC bitmap instrumentation inside C++ constructor and destructor bodies. Important symbols are `Value::Value`, `Value::~Value`, `@__profbm_*`, `@__profc_*`, and the temporary `%mcdc.addr` used to build bit indices before updating the bitmap. Integration role: proves MC/DC logic works for special member functions, not only normal functions. Study note: comments document the exact per-condition shift scheme and bitmap update sequence.
