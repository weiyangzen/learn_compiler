# Research: sources/llvm-project/clang/test/SemaCXX/delete-and-function-templates.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/delete-and-function-templates.cpp`
Purpose: tests how deleted function templates and deleted specializations interact with overload resolution and SFINAE. Key namespaces `test_sfinae_and_delete` and `test_explicit_specialization_of_member` exercise free functions, member functions, nested member templates, and “deleted definition must be first declaration”; it runs with delayed template parsing and MS extensions too. Integration role: important for candidate viability modeling, especially that deleted entities remain candidates but can SFINAE out dependent `decltype` probes; risk is misclassifying deleted specializations as hard errors or non-candidates.
