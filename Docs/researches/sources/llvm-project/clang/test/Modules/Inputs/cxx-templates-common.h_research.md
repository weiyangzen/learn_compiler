# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-common.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-templates-common.h`
Shared template fixture defining `SomeTemplate`, `DefinedInCommon`, `CommonTemplate::E`, `Std::WithFriend`, `TemplateInstantiationVisibility`, `Outer::Inner`, `WithPartialSpecialization`, `WithExplicitSpecialization`, `WithImplicitSpecialMembers`, alias-template and anonymous-decls helpers, plus `hidden_specializations`. Role is the central dependency for all `cxx-templates-*` headers. Risk/study: many later tests assume exact template names and enum values.
