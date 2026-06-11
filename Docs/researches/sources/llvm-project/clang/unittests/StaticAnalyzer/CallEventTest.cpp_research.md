# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/CallEventTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/CallEventTest.cpp`
- Purpose: regression-tests `CallEvent` details for C++ deallocator calls and a private-method cache stability issue across repeated AST lifecycles.
- Important symbols: `CXXDeallocatorChecker`, `addCXXDeallocatorChecker`, use of `dyn_cast<CXXDeallocatorCall>`, and the repeated Objective-C AST loop in `PrivateMethodCache` test.
- Dependencies/integration: runs the static analyzer on C++ and Objective-C code to inspect call-event modeling.
- Risks/study notes: delete-argument-count expectations are platform-conditional due to sized deallocation defaults. The cache regression test is probabilistic in spirit but uses 100 iterations to amplify dangling-pointer failures.
