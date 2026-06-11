# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineFunctionInfo.h

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineFunctionInfo.h`
- Purpose: declares the full AArch64-specific `MachineFunctionInfo` payload and its accessors, covering stack layout, varargs, SVE/SME state, outlining metadata, linker optimization hints, pointer authentication, unwind needs, and more.
- Important symbols/config: `AArch64FunctionInfo` is large and stateful. Notable fields include callee-save sizes, SVE split-stack accounting, red-zone state, tagged-base-pointer info, return-address signing flags, BTI/PAuthLR flags, Swift async context, stack probing, SME attributes, LOH containers, and jump-table metadata. `SignReturnAddress` enum and nested `MILOHDirective` structure are key public types.
- Dependencies: includes MIR YAML mapping, calling-convention lowering, frame info, linker optimization hints, `AArch64SMEAttributes`, and `AArch64Subtarget`. Several methods rely on target register/frame conventions encoded elsewhere.
- Integration role: central shared state object for many AArch64 passes. The API surface exposes both mutable construction-time decisions and query helpers used later in frame lowering, asm printing, TLS lowering, and MIR serialization.
- Risks: this class caches many derived facts and mixes mandatory, optional, and lazily computed state. Call order matters for setters/getters guarded by asserts (`HasCalleeSavedStackSize`, SVE sizes, etc.). The fallback recomputation path in `getCalleeSavedStackSize(const MachineFrameInfo&)` assumes PEI-assigned offsets and default stack IDs.
- Study notes: read fields in thematic groups: stack/varargs, SVE/SME, security/unwind, LOH/jump tables. The YAML section at the bottom shows which subset is serialized into MIR tests.
