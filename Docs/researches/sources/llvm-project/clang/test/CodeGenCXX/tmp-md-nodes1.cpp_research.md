# Research: sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes1.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes1.cpp`
Debug-info regression for thunk cloning: the original DISubprogram should retain a non-empty `retainedNodes` list while the cloned thunk gets an empty list. The functional behavior is just emitting the varargs thunk for `CharlieImpl::bravo(...)`; the real target is metadata correctness without assertions.
