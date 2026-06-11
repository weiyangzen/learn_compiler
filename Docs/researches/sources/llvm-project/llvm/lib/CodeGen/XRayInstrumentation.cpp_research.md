# Research: sources/llvm-project/llvm/lib/CodeGen/XRayInstrumentation.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/XRayInstrumentation.cpp`
- Purpose: machine-level XRay instrumentation pass that inserts patchable entry/exit/tail-call pseudo-instructions according to function attributes and target return conventions.
- Important symbols/config: `InstrumentationOptions`, `XRayInstrumentation`, legacy and NPM pass wrappers; attribute logic centers on `function-instrument=xray-always|xray-never`, `xray-ignore-loops`, `xray-instruction-threshold`, `xray-skip-entry`, and `xray-skip-exit`.
- Dependencies/integration: consumes `MachineFunction`, `MachineDominatorTree`, `MachineLoopInfo`, `TargetInstrInfo`, target triple, and `TargetOpcode::{PATCHABLE_FUNCTION_ENTER, PATCHABLE_FUNCTION_EXIT, PATCHABLE_RET, PATCHABLE_TAIL_CALL}`; preserves CFG analyses.
- Risks/study notes: instrumentation policy depends on machine-instruction count plus loop presence unless forced. Exit handling is architecture-specific: some targets replace returns, others prepend exit sleds. Tail-call handling is selectively enabled, and unsupported XRay targets emit a diagnostic instead of mutating code.
