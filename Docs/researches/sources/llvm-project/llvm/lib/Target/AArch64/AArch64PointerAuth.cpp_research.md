# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PointerAuth.cpp

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PointerAuth.cpp`
- Purpose: Lowers `PAUTH_PROLOGUE`/`PAUTH_EPILOGUE` pseudos into real AArch64 pointer-authentication, unwind, and return instructions at `MachineFunction` level.
- Important symbols: `AArch64PointerAuthImpl::run`, `signLR`, `authenticateLR`, `emitPACSymOffsetIntoReg`, `emitPACCFI`, `getCheckerSizeInBytes`. Legacy and new-pass-manager wrappers are both present.
- Dependencies: Uses `AArch64FunctionInfo` for policy (`shouldSignWithBKey`, `branchProtectionPAuthLR`, unwind needs, signing label storage), `AArch64Subtarget` for feature checks (`hasPAuth`, `hasPAuthLR`), `AArch64FrameLowering` for tail-call stack restoration cases, `CFIInstBuilder` for DWARF, and Windows SEH pseudos.
- Integration role: Sits after pseudo insertion from frame lowering/prologue-epilogue logic and before final MI lowering. It coordinates architectural variants (`PACIASP`, `PACIBSP`, `RETAA`, `RETAB`, `AUT*1716`, `PACM`, `*PC` forms), CFI emission, and Windows unwind behavior.
- Risks: Logic is highly feature- and ABI-sensitive. Special cases include `ShadowCallStack`, tail calls with `FPDiff`, Mach-O B-key handling, async vs normal DWARF CFI, and combined return/auth instructions. Incorrect ordering or symbol labeling could break unwinders or mis-authenticate LR.
- Study notes: Read alongside `AArch64PointerAuth.h`, `AArch64PrologueEpilogue.cpp`, and `AArch64FunctionInfo` to understand when pseudos are emitted and what policy bits drive the expansion.
