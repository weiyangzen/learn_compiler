# Research: sources/llvm-project/clang/test/CIR/CodeGen/copy-constructor-memcpy.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/copy-constructor-memcpy.cpp`
- Purpose: verifies that a trivial copy in a user-defined constructor is emitted as aggregate copy/memcpy, not as a call to a synthesized copy constructor.
- Important symbols/config: `struct W { S s; W(const S &src) : s(src) {} }`; CIR asserts `cir.copy` and explicitly rejects `cir.call @_ZN1SC...`.
- Dependencies: trivial special-member analysis and aggregate copy lowering to `llvm.memcpy`.
- Integration role: codifies the “memcpy-equivalent special member” optimization path in CIR.
- Risks: only one trivial nested-member case; does not cover padding-sensitive, non-trivial, or base-class copies.
- Study notes: the `CIR-NOT` line is the core requirement.
