# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-field-attr.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-field-attr.cpp`
Purpose: validates `[[clang::unsafe_buffer_usage]]` on fields and the propagation of that annotation into reads/writes/assignments. Key symbols are annotated pointer/array/size fields in structs, classes, unions, templates, anonymous structs, and the small local `std::span` stub used to show interactions with `.data()`/`.size()`. Integration role is distinct from flow-based unsafe buffer detection: fields explicitly marked unsafe should warn on use even without proving a concrete out-of-bounds access. Risks/study notes: one anonymous-struct case intentionally does not warn because the attribute is attached to the enclosing field, not the promoted member.
