# Research: sources/linux/arch/powerpc/include/asm/reg_8xx.h

## Purpose
Supplies the MPC8xx-specific register numbers and cache/debug command bits that supplement the generic PowerPC register catalog.

## Important APIs/data structures
The header defines special cache-control SPRs (`SPRN_IC_CST`, `SPRN_DC_CST`, and related address/data registers), debug SPRs such as `SPRN_CMPA`, `SPRN_LCTRL1`, and `SPRN_LCTRL2`, MSR-manipulation registers (`SPRN_EIE`, `SPRN_EID`, `SPRN_NRI`), and command/status bits for instruction and data cache control (`IDC_*`, `DC_*`).

## Control flow
No executable code lives here. Low-level 8xx code uses these constants to issue cache enable/disable, invalidate, flush, lock, writethrough, and endian-mode commands or to configure debug/watchpoint behavior through the listed control registers.

## Dependencies
This file is an architecture supplement to `reg.h` and assumes MPC8xx-specific low-level code that can access the listed SPRs. Some declarations are additionally guarded by `CONFIG_PPC_8xx`.

## Integration points
It is consumed by 8xx cache-management, exception, and debug code that cannot be expressed with the generic PowerPC register set alone. The special MSR manipulation registers also connect it to low-level interrupt enable/disable sequences.

## Risks
These definitions are highly platform-specific and map directly onto old embedded cores, so reusing them outside that family is unsafe. Cache-control commands in particular are stateful and easy to misuse if the caller does not pair them with the correct address or status sequencing.

## Test/build signals
Build confidence comes from PPC8xx kernel configurations compiling the low-level cache and debug paths. Runtime validation requires correct cache enable/flush behavior, expected interrupt-state transitions, and functioning debug/watchpoint support on MPC8xx hardware.
