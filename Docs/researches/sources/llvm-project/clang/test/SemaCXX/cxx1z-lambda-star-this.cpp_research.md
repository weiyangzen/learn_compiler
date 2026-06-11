# Research: sources/llvm-project/clang/test/SemaCXX/cxx1z-lambda-star-this.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-lambda-star-this.cpp`
Purpose: exercises C++17 `[*this]` capture semantics, cv-qualification propagation, nested lambdas, copy requirements, and delayed/MS parsing modes. Key symbols are `is_same`, multiple classes with deleted copy ctors, and nested lambdas that assert `decltype(this)` inside varying capture styles. Integration role is Sema coverage for synthesized closure fields and `this` semantics; risk is incorrect constness, accidental copies, and nested context propagation.
