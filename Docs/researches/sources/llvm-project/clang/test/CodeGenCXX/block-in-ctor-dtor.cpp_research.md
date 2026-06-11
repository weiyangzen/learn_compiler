# Research: sources/llvm-project/clang/test/CodeGenCXX/block-in-ctor-dtor.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/block-in-ctor-dtor.cpp`
Checks that multiple block literals created inside constructors and destructors get unique internal invoke functions, including within a class with virtual inheritance. Important symbols are `Zone::Zone`, `Zone::~Zone`, `X::X`, and `X::~X`; checks assert distinct `block_invoke` names for each literal site. Integration role is name mangling and emission stability for blocks in special member functions; risk is symbol collision across ctor/dtor variants.
