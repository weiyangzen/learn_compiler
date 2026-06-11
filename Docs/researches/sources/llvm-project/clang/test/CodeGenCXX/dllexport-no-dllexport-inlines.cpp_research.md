# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-no-dllexport-inlines.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-no-dllexport-inlines.cpp`
Purpose: compares default behavior against `-fno-dllexport-inlines` for inline members of exported classes and exported template instantiations. It checks that simple inline member bodies lose `dllexport` and become `linkonce_odr` under the flag, while inline functions with static locals still keep exported associated globals, and out-of-line definitions stay exported.

Key symbols are `ExportedClass`, `TemplateExportedClass<T>`, `TemplateNoAttributeClass<T>`, and `ImportedClass`. Dependencies are MSVC ABI codegen, optimization-sensitive `available_externally` emission for imported inline functions, and static-local symbol generation. Integration role: validates the front-end switch that suppresses exporting inlines without breaking static-local storage semantics. Risks/study notes: the test documents asymmetry between code bodies and their static locals, plus different behavior for explicit class instantiation vs plain use.
