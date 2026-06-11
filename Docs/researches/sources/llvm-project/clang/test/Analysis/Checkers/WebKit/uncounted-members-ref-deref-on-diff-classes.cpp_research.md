# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members-ref-deref-on-diff-classes.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members-ref-deref-on-diff-classes.cpp`
Purpose: `webkit.NoUncountedMemberChecker` test for a class inheriting ref behavior from a base with `ref` and a templated base with `deref`.  
Key symbols/deps: `RefCountedBase`, `RefCounted<T>`, `TreeNode::m_parent`; study note is capability inference should still classify `TreeNode*` as ref-countable and ban raw member storage.
