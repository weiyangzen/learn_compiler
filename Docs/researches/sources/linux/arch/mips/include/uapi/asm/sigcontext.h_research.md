# Research: sources/linux/arch/mips/include/uapi/asm/sigcontext.h

## Purpose
Defines the MIPS signal-frame register context layout exported to userspace, including extension-context flags. It is the core ABI for signal delivery, signal return, and userland crash/debug tooling.

## Important APIs/Data Structures
Key structs: `struct extcontext`, `struct definition`, `struct sigcontext`. Prominent macros/constants: `USED_FP`, `USED_FR1`, `USED_HYBRID_FPRS`, `USED_EXTCONTEXT`.

## Control Flow
Declarative, but the `USED_*` flags and embedded context structures determine how runtime signal frames advertise optional FP or extended state.

## Dependencies
Direct dependencies: `linux/types.h`, `asm/sgidefs.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by signal handling code, libc signal trampolines, debuggers, and crash dump tooling. Closely related to `ptrace.h`, `reg.h`, and FPU register conventions.

## Risks
Very high ABI sensitivity. Layout or flag mistakes break signal return or userland register recovery.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
