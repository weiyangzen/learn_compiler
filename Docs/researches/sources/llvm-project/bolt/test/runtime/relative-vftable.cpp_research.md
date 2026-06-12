# Research: sources/llvm-project/bolt/test/runtime/relative-vftable.cpp

## Purpose
This split-file C++ runtime test checks BOLT handling of Clang's experimental relative C++ ABI vtables.

## Important APIs/data structures
The generated files define `Base` and `Derived` classes with virtual methods. `Derived::goo` lives in a separate translation unit, while other methods and `main` are in `main.cpp`.

## Control flow
`main` constructs `Derived`, stores it through a `Base *`, and performs three virtual calls. Expected dispatch reaches all derived methods.

## Dependencies
The test uses `split-file`, `%clangxx`, `lld`, `-fno-rtti`, `-fexperimental-relative-c++-abi-vtables`, BOLT `--trap-old-code`, and `FileCheck`.

## Integration points
It targets BOLT's vtable reference analysis and code trapping in binaries using relative vtable entries.

## Risks
Relative vtables encode offsets rather than absolute pointers; incorrect relocation or trapping can break virtual dispatch.

## Test/build signals
Both original and bolted executables must print `derived_foo`, `derived_bar`, and `derived_goo` in order.
