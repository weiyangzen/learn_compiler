# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PointerAuth.h

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PointerAuth.h`
- Purpose: Declares pointer-authentication check modes and CLI-enum helper macros shared by AArch64 pointer-auth code.
- Important symbols: `enum class AuthCheckMethod` with `None`, `DummyLoad`, `HighBitsNoTBI`, `XPACHint`, `XPAC`; `AUTH_CHECK_METHOD_CL_VALUES_COMMON`; `AUTH_CHECK_METHOD_CL_VALUES_LR`; `getCheckerSizeInBytes`.
- Dependencies: Pulls in `MachineBasicBlock` and `Register` headers, but is mainly an interface header for backend code and command-line option declarations elsewhere.
- Integration role: Documents checker semantics for authenticated pointers, especially cases where authentication alone may not fault and explicit validation is required.
- Risks: `HighBitsNoTBI` explicitly assumes TBI disabled; `XPACHint` is LR-only; `XPAC` requires Armv8.3. Misapplying a method could silently weaken protection or break control flow.
- Study notes: The inline pseudo-assembly comments are the most useful part; they explain why checker size accounting in the `.cpp` matters.
