# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefMemberChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/WebKit/RawPtrRefMemberChecker.cpp`
- Purpose: framework plus three concrete checkers that ban raw pointer/reference members, ivars, and properties to unsafe pointee categories: ref-countable, CheckedPtr-capable, or retainable.
- Important symbols: abstract `RawPtrRefMemberChecker`, `visitRecordDecl`, `visitMember`, `visitObjCDecl`, `visitIvarDecl`, `visitObjCPropertyDecl`, `visitPropImpl`, `isPropImplUnsafePtr`, `reportBug`; concrete subclasses `NoUncountedMemberChecker`, `NoUncheckedPtrMemberChecker`, `NoUnretainedMemberChecker`.
- Dependencies: `PtrTypesSemantics`, optional `RetainTypeChecker`, ObjC AST classes, `DiagOutputUtils`.
- Integration role: TU-wide structural checker over C++ record fields and Objective-C properties/ivars, with property-synthesis handling to avoid duplicate reports.
- Risks: safety policy is mostly type-based and can unwrap nested pointer layers until an unsafe pointee is found; ObjC property handling treats `assign` specially and relies on ARC/default-synthesis state from `RetainTypeChecker`.
- Study notes: smart-pointer classes themselves are skipped wholesale; for unretained checks, typedef-wrapped retainable types can change how the diagnostic prints via `printPointer`.
