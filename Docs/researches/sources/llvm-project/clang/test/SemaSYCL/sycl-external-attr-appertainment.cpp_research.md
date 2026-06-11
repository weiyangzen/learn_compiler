# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr-appertainment.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-external-attr-appertainment.cpp`
Purpose: appertainment-only coverage for `clang::sycl_external`. Important symbols: bad globals, namespace, enum, parameter, empty attribute declaration, concept case. Dependencies: host and device SYCL across C++17/20/23. Integration role: guards parser/Sema from accepting the attribute anywhere except functions. Risks: mostly parser-attachment coverage. Study notes: useful quick reference for all the non-function surfaces that must reject the attribute.
