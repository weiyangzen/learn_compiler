# Research: sources/linux/arch/arc/kernel/unaligned.h

## Purpose
Declares the ARC misaligned-access emulation hook and provides a no-op failure stub when emulation is disabled.

## Important APIs/Data Structures
- `misaligned_fixup(unsigned long address, struct pt_regs *regs, struct callee_regs *cregs)` is the sole API.
- Forward declarations for `struct pt_regs` and `struct callee_regs` avoid heavy header coupling.

## Control Flow
- With `CONFIG_ARC_EMUL_UNALIGNED`, callers link to the real implementation in `unaligned.c`.
- Without it, the inline stub always returns `1`, meaning "not fixed" and forcing the trap layer down the normal fault path.

## Dependencies
- Controlled entirely by `CONFIG_ARC_EMUL_UNALIGNED`.
- Used by trap code that already owns the real register structures.

## Integration Points
- Included by `traps.c` and `unaligned.c`.
- The return convention is part of the trap-handling contract: `0` means emulation succeeded, non-zero means escalate.

## Risks
- Very small header, but the return-value semantics must remain consistent with trap code.
- Stub behavior means disabling the config changes runtime behavior from recovery to SIGBUS/fatal handling.

## Test/Build Signals
- Build-time signal is whether the inline stub or external symbol is selected by configuration.
- Runtime signal is binary: misaligned user accesses are either emulated or not, depending on config.
