# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.h

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.h`

- **Purpose:** Public declaration of the AArch64 register-info layer; it defines the backend-facing contract implemented in `AArch64RegisterInfo.cpp`.
- **Important symbols:** Declares CSR/preserved-mask hooks (`getCalleeSavedRegs`, `getCallPreservedMask`, `getTLSCallPreservedMask`, `getWindowsStackProbePreservedMask`), reserved-register queries, frame-index/materialization hooks, register-allocation hints, `regNeedsCFI`, and `shouldCoalesce`.
- **Dependencies/configuration:** Includes generated `AArch64GenRegisterInfo.inc`; forward-declares `MachineFunction`, `RegScavenger`, `TargetRegisterClass`, and `Triple`. The stored `Triple &TT` lets implementation choose Darwin vs ELF behavior.
- **Integration role:** Used by the rest of the AArch64 backend as the typed façade over generated register metadata. The cost hooks (`getCSRCost`, `getCSRFirstUseCost`) also feed allocator heuristics.
- **Risks/quirks:** This interface mixes core virtual overrides with AArch64-only helper APIs, so callers need to know which methods are generic backend hooks vs target-private utilities. Semantics such as “strictly reserved” vs “reserved for RA” are intentionally distinct.
- **Study notes:** Read this header alongside the `.cpp` and `.td` file: header shows the surface area, `.cpp` shows policy, `.td` shows the underlying register universe.
