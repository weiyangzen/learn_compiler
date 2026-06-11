# Research: sources/llvm-project/clang/examples/CallSuperAttribute/CallSuperAttrInfo.cpp

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/examples/CallSuperAttribute/CallSuperAttrInfo.cpp`
Attribute + frontend plugin example enforcing a `call_super` contract on virtual methods. `MarkedMethods` is a global `SmallPtrSet`; `CallSuperAttrInfo` marks virtual methods during parsing, `CallSuperConsumer` performs late validation (including warning on `final`), and `CallSuperVisitor` traverses method bodies to detect missing base calls and emits warnings/notes. Integration role is demonstrating attribute plugins that store side metadata instead of AST attrs; risk is global state persistence and the non-AST storage choice means dumps/matchers/pretty-printing lose attribute information.
