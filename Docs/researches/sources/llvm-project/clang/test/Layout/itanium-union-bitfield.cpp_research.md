# Research: sources/llvm-project/clang/test/Layout/itanium-union-bitfield.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/itanium-union-bitfield.cpp`
Purpose: regression test for Itanium-layout unions with bit-fields under `-fms-layout-compatibility=itanium`, checking dumped AST record layout rather than codegen behavior. Key symbols are `ALIGN4`, `union A`, and `union B`; `__MVS__` conditionally forces `aligned(4)` so z/OS matches the expected union size/alignment, and out-of-line constructors make the unions nontrivial enough to exercise C++ layout paths. Integration role: this guards ABI layout compatibility across targets, especially union bit-field size/dsize/nvalign reporting; risk is target-specific bit-field alignment drift, particularly on z/OS and with oversized bit-fields like `char f1 : 35`.
