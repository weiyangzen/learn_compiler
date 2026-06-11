# Research: sources/llvm-project/clang/test/AST/ByteCode/nullable.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/nullable.cpp`
- Purpose: checks `nonnull` attribute enforcement during constant evaluation for free functions, member functions, function pointers, and lambdas. It compares new and old interpreters with identical diagnostics.
- Important symbols are `simple1/simple2`, `methods::S::foo/foo2/foo3`, `fnptrs::applyBinOp`, and `lambdas::lstatic`. Integration role is semantic attribute enforcement in constexpr calls; risks are incorrect attribute indexing on methods/varargs and misclassification of null-member-call diagnostics versus null-argument diagnostics.
