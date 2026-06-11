# Research: sources/llvm-project/clang/test/CIR/CodeGen/virtual-destructor-calls.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/virtual-destructor-calls.cpp`
Purpose: checks CIR handling of C++ destructor variants and vtable-driven deletion semantics on `aarch64-none-linux-android21` under `-std=c++20 -mconstructor-aliases -O0`.

Important symbols/configuration: classes `A`, `B`, `C`, `D`, `Member`, plus namespace `PR12798`. Key ABI names are the Itanium destructor variants `D0`/`D1`/`D2`. The test expects CIR aliases for complete destructors when there are no virtual bases, explicit base-class destruction order, deleting destructors calling `_ZdlPvm`, and a pure-virtual deleting destructor path lowering to `cir.trap` / `llvm.trap`.

Dependencies/integration role: depends on Itanium C++ ABI naming and Clang CIR C++ ABI lowering. It verifies that CIR models destructor aliasing, base adjustment (`cir.base_class_addr`), member destruction, qualified non-virtual destructor calls in templates, and pure virtual deletion behavior.

Risks: the header comments document current limitations: no proper LLVM IR dialect support for function-pointer globals, and TODO/FIXME notes around alias emission and `unnamed_addr`. This is a fragile ABI test because small linkage or alias policy changes will rewrite many checks.

Study notes: `B::~B()` and `C::~C()` are empty in source; the interesting behavior is synthesized by ABI lowering. `PR12798::f` is a focused regression test ensuring `p->A::~A()` remains a qualified base destructor call through template instantiation.
