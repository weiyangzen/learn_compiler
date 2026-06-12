# Research: sources/linux/arch/arm/kernel/smccc-call.S

## Purpose
This file provides the raw ARM SMC/HVC calling stubs used to invoke firmware according to the ARM SMCCC convention.

## Important APIs/data structures
- `__arm_smccc_smc`.
- `__arm_smccc_hvc`.
- Internal macro `SMCCC`: common calling sequence shared by the two entry points.
- Optional quirk structure handling via `struct arm_smccc_quirk` field offsets.

## Control flow
The common macro saves `r4-r7`, loads arguments `a4-a7` from the caller stack into those registers, executes either `SMC` or `HVC`, optionally records the Qualcomm A6 quirk state (`r6`) into the quirk structure, restores `r4-r7`, then writes result registers `r0-r3` into the caller-provided `arm_smccc_res` buffer before returning.

## Dependencies
- Firmware opcode macros from `<asm/opcodes-sec.h>` and `<asm/opcodes-virt.h>`.
- Result/quirk ABI definitions from `<linux/arm-smccc.h>`.
- Unwind annotations from `<asm/unwind.h>`.

## Integration points
- Backend for ARM firmware interfaces, including PSCI and other SMCCC-based services.
- Called from higher-level C wrappers elsewhere in the architecture or drivers.

## Risks
- Calling convention bugs here affect all firmware-mediated services.
- Stack argument offsets and quirk handling must stay synchronized with the public SMCCC C prototypes.

## Test/build signals
- Runtime validation comes indirectly from PSCI/SMCCC consumers functioning correctly.
- The explicit quirk path is a signal that Qualcomm firmware compatibility is expected and should not regress.
