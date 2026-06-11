# Research: sources/llvm-project/clang/test/ExtractAPI/method_template_spec.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/method_template_spec.cpp`
Extends the previous case with an in-class explicit specialization. It expects both the primary method template and specialized `Bar<int>` as a `Method Template Specialization`, each with separate precise IDs and `memberOf` relationships to `Foo`. Study note: this distinguishes template-member specialization serialization from ordinary overloaded methods.
