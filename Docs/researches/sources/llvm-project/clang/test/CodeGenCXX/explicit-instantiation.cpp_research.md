# Research: sources/llvm-project/clang/test/CodeGenCXX/explicit-instantiation.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/explicit-instantiation.cpp`

- Purpose: verifies linkage/emission rules for explicit template instantiation declarations/definitions, early vs late instantiation, nested classes, static locals, and defaulted members.
- Important symbols/config: `plus`, namespaces `EarlyInstantiation`, `LateInstantiation`, `PR21718`, `NestedClasses`, `ExportedStaticLocal`, `DefaultedMembers`, and forward explicit instantiations of `S<int>` members before definitions.
- Dependencies/integration: covers `weak_odr`, `linkonce_odr`, `available_externally`, MS vs Itanium differences, and emission of special members triggered by explicit instantiation.
- Risks/study notes: linkage downgrades after an `extern template` are a key subtlety. Good file for learning how Clang separates “instantiated for semantics” from “emitted for codegen”.
