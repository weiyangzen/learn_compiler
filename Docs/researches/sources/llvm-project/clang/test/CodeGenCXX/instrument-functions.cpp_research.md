# Research: sources/llvm-project/clang/test/CodeGenCXX/instrument-functions.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/instrument-functions.cpp`
- Purpose: verifies `-finstrument-functions` adds entry/exit instrumentation attributes except on `no_instrument_function`, and does not crash on a trivial static object case.
- Important symbols/config: `test1`, `test2` with attribute, and namespace `rdar9445102` static initializer object.
- Dependencies/integration: Itanium ABI triple, `-disable-llvm-passes`; checks function attributes rather than inserted call bodies.
- Risks/study notes: instrumentation-policy test; also a historical crash guard.
