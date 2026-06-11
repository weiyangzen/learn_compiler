# Research: sources/llvm-project/clang/lib/CIR/CodeGen/ABIInfo.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/ABIInfo.h`
- Purpose: Minimal base abstraction for CIR ABI handling.
- Important symbols/configuration: `ABIInfo` stores a reference to `CIRGenTypes`, deletes the default constructor, and has a virtual destructor.
- Dependencies/integration: Serves as a shared base for ABI-specific CIR codegen classes; forward-declares `CIRGenFunctionInfo` and `CIRGenTypes`.
- Risks/study notes: Very small interface in this view; real behavior is elsewhere, so this header mainly establishes ownership/lifetime expectations and polymorphic use.
