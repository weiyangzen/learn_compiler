# Research: sources/llvm-project/llvm/lib/CodeGen/MachineVerifier.cpp

Source group: `group-006296-3e8ab4afba32`
Grouped report: `Docs/researches/groups/group-006296-3e8ab4afba32_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineVerifier.cpp`
Purpose: implements LLVM’s machine-level verifier pass for `MachineFunction`, checking MIR structural correctness, CFG consistency, operand/form constraints, register typing/class/bank invariants, liveness data (`LiveVariables`, `LiveIntervals`, `LiveStacks`, `SlotIndexes`), stack frame metadata, stack protector placement, PHIs, bundles, debug metadata, and many GlobalISel generic opcode rules.

Important symbols/configuration:
`MachineVerifier` is the core worker with constructors for legacy pass, new pass manager, and direct verification entrypoints. `ReportedErrors` serializes error reporting across threads via `ReportedErrorsLock` and can fatal on first error. `BBInfo` caches per-block reachability, live-in/out/killed/passed/required vreg sets, and predecessor/successor sets. Public integration points are `MachineVerifierPass::run`, `MachineVerifierLegacyPass`, `createMachineVerifierPass`, and `MachineFunction::verify(...)` overloads. Verification behavior depends heavily on `MachineFunctionProperties` such as `hasNoVRegs`, `hasFailedISel`, `hasSelected`, `hasRegBankSelected`, `hasTracksDebugUserValues`, `hasNoPHIs`, and `hasTiedOpsRewritten`. The hidden enabling note in the header comment is `-verify-machineinstrs`.

Dependencies:
Consumes target hooks and metadata from `TargetInstrInfo`, `TargetRegisterInfo`, `RegisterBankInfo`, `TargetLowering`, `MachineFrameInfo`, `MCAsmInfo`, and IR personality/inline-asm/intrinsic metadata. Uses optional analyses from legacy PM or MFAM cache: `LiveIntervals`, `LiveVariables`, `LiveStacks`, `SlotIndexes`. Also invokes `MachineConvergenceVerifier` and locally computes a `MachineDominatorTree` when convergence tokens exist.

Integration role:
This is a late/throughout-pipeline integrity gate for MIR producers and transforms. It validates both generic pre-isel MIR and selected target MIR, with extensive opcode-specific checks in `verifyPreISelGenericInstruction` and selected-MIR checks in `visitMachineInstrBefore`/`visitMachineOperand`. The verifier cross-checks target-declared operand constraints against actual operands and cross-validates analysis products against instruction semantics, making it the main debugging backstop for backend pass bugs.

Risks:
The file is large and rule-dense, so behavior is easy to regress when new opcodes, operand forms, or properties are introduced. Generic opcode verification is highly manual; missing a new `TargetOpcode` case can silently weaken checks. Some rules intentionally tolerate transient invalid states (`hasFailedISel`, generic vregs before selection, bundle/header exceptions), so misuse of function properties can mask bugs. Liveness checks are subtle around PHIs, early-clobber, subranges, regunits, bundled instructions, and EH pads.

Study notes:
Follow the lifecycle: `verify()` initializes context, pulls optional analyses, walks MBBs/instructions/operands, then runs whole-function postpasses in `visitMachineFunctionAfter()`. Key reading anchors are `visitMachineBasicBlockBefore`, `visitMachineInstrBefore`, `visitMachineOperand`, `checkLiveness*`, `calcRegsPassed`, `calcRegsRequired`, `checkPHIOps`, `verifyLiveInterval`, `verifyStackFrame`, and `verifyStackProtector`. The file doubles as executable documentation for MIR invariants, especially for GlobalISel typing/banking rules and live interval semantics.
