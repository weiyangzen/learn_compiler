# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-base-cast.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-base-cast.cpp`
Purpose: validate codegen for converting a most-derived pointer through virtual bases under Itanium and MSVC ABIs. Functions `a`, `b`, `c`, and `d` inspect vbase offsets via negative-offset loads (Itanium) or vbtable lookups (MSVC), including a nonzero `vbptr` offset inside `F`. This is pure ABI layout logic; wrong offsets would silently misaddress base subobjects.
