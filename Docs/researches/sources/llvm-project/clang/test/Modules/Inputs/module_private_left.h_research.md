# Research: sources/llvm-project/clang/test/Modules/Inputs/module_private_left.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/module_private_left.h`
Declares/defines many `__module_private__` entities: `HiddenStruct`, overloaded templates `f1`, private class template `vector`, typedef `Integer`, and `vec_float`. Role is module-private visibility/merging fixture. Risk/study: duplicate private decls are intentional.
