# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMCallLowering.cpp

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallLowering.cpp`
- Purpose: GlobalISel call-lowering implementation for ARM, covering formal args, calls, and returns.
- Important symbols: `isSupportedType()` is the front-door filter and currently accepts only simple scalar integer/FP types plus homogeneous arrays/structs; 64-bit support is effectively limited to `f64`. `ARMOutgoingValueHandler` and `ARMIncomingValueHandler` implement ABI register/stack assignments, including custom handling for split `f64`. `lowerReturnVal`, `lowerReturn`, `lowerFormalArguments`, `lowerCall`, and `enableBigEndian()` are the top-level entry points.
- Dependencies/config: depends on `ARMTargetLowering` calling-convention assigners, `ARMSubtarget`, `ARMBaseInstrInfo` helpers (`predOps`, `getBLXOpcode`, `gettBLXrOpcode`, `getBLXpredOpcode` indirectly via `getCallOpcode`), GlobalISel MIR builder utilities, and a hidden CLI flag `enable-arm-gisel-bigendian`.
- Integration role: this is the ARM GlobalISel ABI bridge from generic IR-level call signatures to machine registers, stack slots, regmasks, call-sequence pseudos, and return-value copies.
- Risks/study notes: support is deliberately incomplete: no Thumb1-only, no long calls, no varargs, no byval lowering here, and very limited type coverage. Endianness-sensitive `f64` splitting/merging is handled manually; that is a high-risk correctness area. `CallReturnHandler` adds implicit defs to the call instruction rather than live-ins, which is easy to miss when tracing dataflow.
