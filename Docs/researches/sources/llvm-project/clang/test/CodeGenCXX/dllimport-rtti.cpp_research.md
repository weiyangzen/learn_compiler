# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-rtti.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-rtti.cpp`
Purpose: checks RTTI/vtable linkage for `dllimport` classes and related derived/local objects. It distinguishes a fully imported class with inline virtual (`S`), an imported class with out-of-line virtual declaration (`V`), and a class with only an imported virtual member (`W`).

Important symbols are MSVC RTTI fragments (`??_R*`, `??_S*`) and GNU `_ZTV`, `_ZTI`, `_ZTS` symbols. Dependencies are MSVC vs GNU/Cygwin RTTI models and object definitions `s`, `u`, `v`, `w` that force emission. Integration role: ensures import attributes are applied at the correct granularity to class metadata. Risk/study note: `W` is the key contrast case showing that an imported virtual member does not make the whole class metadata imported.
