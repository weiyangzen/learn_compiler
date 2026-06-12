# Research: sources/linux/arch/s390/include/uapi/asm/runtime_instr.h

## Purpose
Defines the control block and instruction helpers used to configure s390 runtime instrumentation from software that understands the hardware facility.

## Important APIs/data structures
`struct runtime_instr_cb` is the core object. It contains base addresses plus many packed control bits for sampling, authorization, branch filtering, counters, and mode selection. `load_runtime_instr_cb()` and `store_runtime_instr_cb()` are inline assembly wrappers around the `LRIC` and `STRIC` instructions. `S390_RUNTIME_INSTR_START` and `S390_RUNTIME_INSTR_STOP` provide simple action constants.

## Control flow
Callers populate a control block in memory, execute `load_runtime_instr_cb()` to arm hardware state, then can snapshot the active state back with `store_runtime_instr_cb()`. The actual tracing and counter progression happen in hardware outside this header.

## Dependencies
Depends on `linux/types.h` and on CPUs that implement the runtime instrumentation instructions.

## Integration points
Used by kernel or privileged tooling that wants fine-grained execution instrumentation without inventing its own register encoding. The control block layout must match the processor architecture exactly.

## Risks
Bitfields are architecture-defined and packed, so compiler-layout assumptions matter. Incorrect flag combinations or use on unsupported hardware will fail at runtime rather than at compile time.

## Test/build signals
Build signal is successful assembly of the inline `.insn` forms. Runtime signal requires hardware support and is validated by successful load/store of the control block and expected instrumentation behavior.
