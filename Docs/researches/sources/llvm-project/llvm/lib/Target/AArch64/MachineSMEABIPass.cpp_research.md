# Research: sources/llvm-project/llvm/lib/Target/AArch64/MachineSMEABIPass.cpp

Source group: `group-006427-e1414398333e`
Grouped report: `Docs/researches/groups/group-006427-e1414398333e_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MachineSMEABIPass.cpp`

Purpose: LLVM `MachineFunctionPass` for AArch64 SME ABI handling around ZA/ZT0 state. It computes where machine code must enter specific SME states before instructions or calls, then inserts save/restore/mode-switch sequences so functions respect private/shared/agnostic ZA ABI rules without CFG surgery. The core strategy is edge-bundle state assignment: every incoming/outgoing bundle gets one ZA state, which makes each basic block have a consistent entry state across predecessors.

Important symbols and configuration:
- `enum ZAState`: state lattice used by the pass: `ACTIVE`, `ACTIVE_ZT0_SAVED`, `LOCAL_SAVED`, `LOCAL_COMMITTED`, `ENTRY`, `OFF`, plus `ANY`.
- `enum LiveRegs`: tracks only clobber-sensitive physregs this pass may need to preserve (`NZCV`, `W0`, `W0_HI` / `X0`).
- `InstInfo`, `BlockInfo`, `FunctionInfo`: analysis products describing required state at instruction/block/function granularity.
- `EmitContext`: lazily allocates frame objects or vregs for TPIDR2 block, ZT0 spill slot, and agnostic ZA save buffer; `needsSaveBuffer()` drives final buffer allocation insertion.
- `getInstNeededZAState(...)`: maps pseudos, returns, and explicit ZA/ZT0 physreg operands to required pre-instruction state.
- `collectNeededZAStates(...)`: reverse walk with `LiveRegUnits` to capture required states and live physreg context, also detecting `SMEStateAllocPseudo` as a post-prologue safe insertion point.
- `assignBundleZAStates(...)`: chooses one ZA state per `EdgeBundles` bundle, defaulting/conflict-resolving to `ACTIVE`.
- `emitStateChange(...)`: central transition dispatcher; encodes supported state-machine edges and emits lazy-save/full-save/ZT0 spill/mode toggles.
- Pass prerequisites in `runOnMachineFunction`: function must advertise ZA/ZT0/agnostic SME attrs; non-agnostic requires subtarget SME support; machine IR must be SSA.

Dependencies:
- AArch64 backend internals: `AArch64InstrInfo`, `AArch64FunctionInfo`, `AArch64Subtarget`, register classes/sysregs/opcodes.
- Generic codegen analyses/utilities: `EdgeBundles`, `LivePhysRegs`/`LiveRegUnits`, `MachineOptimizationRemarkEmitter`, `MachineRegisterInfo`, `MachineFrameInfo`.
- Runtime lowering via `LibcallLoweringInfoWrapper` and `RTLIB` helpers for SME support routines such as TPIDR2 save/restore and `__arm_sme_save` / `__arm_sme_restore`.
- ABI-sensitive calling convention checks in `addSMELibCall(...)`.

Integration role:
- Runs late enough that machine IR exists and SSA is preserved, but before register allocation so temporary vreg copies for `X0`/flags are cheap.
- Preserves CFG explicitly; edge-bundle abstraction avoids block splitting or PHI-like ZA modeling.
- Inserts three classes of code:
  - Prologue/setup: `emitSMEPrologue`, optional buffer allocation.
  - Around calls / state boundaries: lazy ZA save/restore, full agnostic save/restore, ZT0-only spill/restore.
  - Exit/mode transitions: `emitZAMode` to toggle ZA or clear `TPIDR2_EL0`.
- Emits optimization remarks tying inserted saves back to reachable marked calls, improving diagnosability.

Risks and sharp edges visible here:
- State machine is partial and guarded by `llvm_unreachable`; unexpected future transitions or marker patterns will hard-fail.
- `assignBundleZAStates` resolves conflicts by forcing `ACTIVE`, which is conservative but may introduce extra saves/restores or activation cost.
- Live register preservation is intentionally narrow (`NZCV`, `W0/X0` only); correctness depends on emission routines not clobbering anything else.
- `findStateChangeInsertionPoint(...)` only accurately tracks `X0` and `NZCV`; heuristic motion may miss better placements and is careful not to cross calls/call-frame-destroy.
- Windows lazy-save path is intentionally unsupported unless SelectionDAG preallocated buffer exists.
- Big-endian TPIDR2 block initialization is fatal/unimplemented.
- `addSMELibCall(...)` notes a `FIXME`: assumes runtime symbol name `StringRef` is null-terminated.
- Private ZA setup can be elided entirely if no instruction needs active ZA, but only for the analyzed patterns in `canElidePrivateZASetup(...)`.

Study notes:
- Read this as two phases: analysis (`collectNeededZAStates`, bundle assignment) then mutation (`insertStateChanges`, allocation emission).
- The pseudo opcodes are the main contract from earlier lowering stages; understanding `InOutZAUsePseudo`, `RequiresZASavePseudo`, `RequiresZT0SavePseudo`, and `SMEStateAllocPseudo` is key.
- The distinction between `LOCAL_SAVED` and `LOCAL_COMMITTED` matters: `LOCAL_SAVED` means lazy-save setup exists; `LOCAL_COMMITTED` means state is committed/off.
- Agnostic ZA is handled with different runtime routines but reuses most of the same state machine and insertion framework.
- EH pads are modeled with fixed entry state `LOCAL_COMMITTED`, and entry blocks with fixed `ENTRY`, which drives special transition handling at function boundaries.
