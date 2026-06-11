# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Subtarget.cpp

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Subtarget.cpp`
Purpose: implements AArch64 subtarget construction, CPU-family-specific tuning properties, feature/policy queries, and several relocation/scheduling decisions.

Important symbols/configuration:
- Hidden options include `aarch64-early-ifcvt`, `aarch64-use-tbi`, `aarch64-macho-enable-nonlazybind`, `aarch64-use-aa`, vector insert/extract base-cost override, reserved-reg lists, LR auth-check override, jump-table minimum, streaming hazard size, `sve-vscale-for-tuning`, subreg-liveness toggle, `sve-use-scalar-inc-vl`.
- `initializeProperties()` hard-codes many per-CPU defaults: alignment, cache line size, prefetch settings, vectorization thresholds, `VScaleForTuning`, jump-table size, etc.
- Constructor wires up GlobalISel components: `AArch64CallLowering`, `InlineAsmLowering`, `AArch64LegalizerInfo`, `AArch64RegisterBankInfo`, instruction selector.
- `ClassifyGlobalReference()` and `classifyGlobalFunctionReference()` decide GOT/direct/tagged-global operand flags.
- `supportsAddressTopByteIgnored()`, `useAA()`, `useScalarIncVL()`, `getAuthenticatedLRCheckMethod()`, `getPtrAuthBlockAddressDiscriminatorIfEnabled()` expose target policy decisions.

Dependencies/integration:
- Central dependency for codegen decisions across frame lowering, instruction selection, scheduling, GlobalISel, pointer authentication, and relocation lowering.
- Works with `AArch64TargetMachine`, `AArch64TargetLowering`, `AArch64InstrInfo`, and generated `AArch64GenSubtargetInfo.inc`.

Risks:
- Many behaviors are policy knobs, not pure hardware facts; hidden command-line flags can materially change backend behavior.
- CPU-property initialization is hard-coded by processor family rather than purely feature-driven, so adding new CPUs requires careful maintenance.
- Tagged globals are forced through the GOT, and non-function globals may use `MO_TAGGED`; relocation handling depends on later pseudo expansion.
- TBI support is intentionally gated by both a flag and OS-version checks.

Study notes:
- This file is where target “personality” lives: tuning, ABI quirks, relocation policy, scheduling defaults.
- Pair with the header to separate stored state from computed policy.
