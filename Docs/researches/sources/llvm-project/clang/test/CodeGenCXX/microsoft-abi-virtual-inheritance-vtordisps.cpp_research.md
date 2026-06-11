# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-virtual-inheritance-vtordisps.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-virtual-inheritance-vtordisps.cpp`
Purpose: low-level codegen test for vtordisp-adjusting thunks used during construction/destruction of classes with virtual inheritance. Important symbols are `D::f` thunk variants and the extended `E`/`G`-related thunk body patterns that load vtordisp, optionally consult vbtable entries, then dispatch to the real override. Integration role: protects thunk implementation details that sit between layout metadata and virtual dispatch in construction states; risk is wrong adjustment order or offset slot selection, and study should trace the exact subtraction/addition sequence in the checks because that encodes the ABI rule directly.
