# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-throw.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-throw.cpp`
Purpose: validates MS exception metadata emission for thrown object types, pointer qualifiers, deleted-copy / move-only cases, default-argument copy helpers, anonymous types, and `std::__GetExceptionInfo`. Important symbols are the emitted `%eh.CatchableType`, `%eh.CatchableTypeArray`, and `%eh.ThrowInfo` constants, plus helpers like `??_ODefault`, `??_OVariadic`, and throws in `f/g/h/i/j`. Integration role: ties C++ source throw semantics to Windows EH type records in `.xdata`; risk lies in catchable-type flags, copy-helper selection, and mangling of unusual types, and study should contrast trivial pointer throws with class throws that need helper ctors or deleted-copy fallbacks.
