# Research: sources/llvm-project/clang/test/CodeGenCXX/lambda-expressions-nested-linkage.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lambda-expressions-nested-linkage.cpp`
- Purpose: covers linkage and mangling of nested lambdas in normal functions, NSDMIs, inline variables, template classes, and generic-lambda capture contexts.
- Important symbols/config: namespaces `non_inline_function`, `non_template`, `lambdas_in_NSDMIs_template_class`, `inline_function`, `lambda_capture_in_generic_lambda`; inline variable `lambda_in_inline_variable`.
- Dependencies/integration: Darwin x86_64, C++11 and C++14; checks internal vs `linkonce_odr` emission and mangled numbering.
- Risks/study notes: broad lambda linkage test; especially useful for local/inline-variable lambda mangling.
