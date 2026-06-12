# Research: sources/linux/arch/x86/kernel/cpu/mce/winchip.c

## Purpose
This file implements ancient Centaur/IDT WinChip C6 machine-check support. It contains a minimal exception handler and the MSR programming required to enable that CPU family’s machine-check reporting.

## Important APIs/data structures
- `winchip_machine_check(struct pt_regs *regs)`: old-style WinChip machine-check handler.
- `winchip_mcheck_init(struct cpuinfo_x86 *c)`: setup hook enabling WinChip-specific MCE signaling.

## Control flow
`winchip_mcheck_init()` reads `MSR_IDT_FCR1`, sets the bit enabling the EIERRINT interrupt on vector 18, clears the bit documented here as enabling MCE, writes the MSR back, sets CR4.MCE, and logs that machine-check reporting is enabled. If an exception arrives, `winchip_machine_check()` emits a simple emergency log and taints the kernel.

## Dependencies
- WinChip-specific FCR1 MSR definitions and generic x86 trap/CR4 helpers.
- Ancient MCE configuration and `core.c` vendor dispatch.

## Integration points
- `core.c` marks `mce_flags.winchip` during ancient CPU init and dispatches exceptions to this handler instead of the modern MCA engine.

## Risks
- This is legacy hardware support with minimal decoding or recovery logic.
- The MSR bit semantics are specific to WinChip and easy to misread when maintaining the code.

## Test/build signals
- Build signals: compiled only with `CONFIG_X86_ANCIENT_MCE`.
- Runtime signals: boot log confirming WinChip machine-check reporting and emergency logs if a WinChip MCE occurs.
