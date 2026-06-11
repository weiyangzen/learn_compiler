# Research: sources/llvm-project/clang/test/Layout/ms-x86-basic-layout.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-basic-layout.cpp`
Purpose: baseline MS layout coverage for mixed nonvirtual/virtual inheritance, aligned bases, vftables, vbtables, vtordisps, arrays of records, typedef’d arrays, and zero-length array members. Important groups are `TestF*` and `F*`, which systematically vary whether the class or its bases are polymorphic or aligned, plus the small array/empty-array structs near the end. Integration role: this is a core reference suite for many general MS record-layout rules; risk is broad because changes here usually indicate framework-level layout regressions rather than a single corner case.
