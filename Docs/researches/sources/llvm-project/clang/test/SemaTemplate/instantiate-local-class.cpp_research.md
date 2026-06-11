# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-local-class.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-local-class.cpp`
Purpose: covers local classes inside function templates, including member functions, virtual functions, lambdas, default arguments/noexcept, forward declarations of local tags, and several regressions on captures and conversions. Key symbols include `f0`, `PR5764::X::Bar`, `local_class_with_virtual_functions::f`, `TemplatePacksAndLambdas::S::f`, `PR17740::C::func`, `PR18653::*`, `PR21332::*`, and `LambdaInDefaultMemberInitializer`; integration is local-entity instantiation and closure type handling, with risk in scope ownership and deferred lambda instantiation.
