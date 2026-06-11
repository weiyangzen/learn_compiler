# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-virtual-inheritance-vtordisps.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-virtual-inheritance-vtordisps.cpp`
Purpose: comprehensive vtable-layout test for vtordisp and vtordispex thunk placement/mangling in virtual inheritance, including access control and several historical bugs. Important symbols are namespaces `simple`, `extended`, `pr17738`, `pr19408`, `access`, `pr19505`, `pr19506`, `pr19519`; the dump output explicitly labels thunk kinds; and the IR checks assert mangled thunk names like `$4...` and `$R...`. Integration role: this file specifies how virtual-inheritance construction-state dispatch is represented in vftables, not just as standalone thunk code; risk is very high because both naming and adjustment semantics are encoded, and study should begin with `simple::A/B/C` before moving to the extended vtordispex cases.
