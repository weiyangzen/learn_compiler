# Research: sources/llvm-project/clang/test/SemaCXX/constant-expression-p2280r4.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constant-expression-p2280r4.cpp`
Purpose: C++23 constexpr regression suite around references, pointers, dynamic type, and P2280R4-adjacent “unknown object” handling, run with and without `-fexperimental-new-constant-interpreter` and under `-Winvalid-constexpr`. Important coverage includes `array_size`, lambda capture of locals, virtual calls on unknown dynamic type, `typeid`, `dynamic_cast`, explicit object parameters, and many GH repro namespaces. Integration role is a semantic contract for Clang’s constant evaluator; main risk is interpreter/non-interpreter divergence, which is explicitly encoded with `interpreter-note`, `nointerpreter-note`, and targeted expected diagnostics.
