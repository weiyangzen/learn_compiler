# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOptionVisitor.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringOptionVisitor.h`
- Declares the visitor interface for option value types and a trait that validates whether a type is supported by the visitor.
- Currently the only explicit supported payload is `std::optional<std::string>`, and `traits::IsValidOptionType<T>` checks for a matching `visit` overload.
- Risk note: adding new option value types requires updating this visitor interface first.
