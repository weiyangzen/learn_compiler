# Research: sources/llvm-project/clang/test/DebugInfo/CXX/decl-member-call.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/decl-member-call.cpp`
Purpose: ensures declared-but-undefined member and nonmember functions still get attached `DISubprogram` metadata when called. Key symbols are `nonmember`, `S::member`, and `main`. Integration role: declaration metadata emission for call sites, important for later call-site info and debugger correlation.
