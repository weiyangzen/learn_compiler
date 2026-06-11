# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx20.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_nontype_cxx20.cpp`
C++20 NTTP suite for floating-point, class-type, complex, reference/pointer subobject rules, converted constants, copy-counting of template parameter objects, string-like structural objects, class NTTP partial specialization matching, structural equality, and diagnostics around temporaries/string literals/type_info/predefined identifiers. Important symbols include `Float`, `Struct`, `Union`, `ClassNTTP::A/B/C`, `StableAddress::str`, `TemplateSpecializations::X/Y/Z`, `CTADPartialOrder`, and `DependentCTAD`. Integration role is major conformance coverage for structural class NTTPs introduced in C++20; risk is both semantic and diagnostic because object identity/equality rules are subtle.
