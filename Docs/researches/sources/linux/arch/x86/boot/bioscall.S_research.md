# Research: sources/linux/arch/x86/boot/bioscall.S

## Purpose
This assembly file provides `intcall`, a controlled real-mode BIOS interrupt wrapper that preserves a clean C-facing register/segment environment around arbitrary BIOS calls.

## Important APIs/Data Structures
- Exported function: `intcall`.
- The function uses a self-modified `INT` instruction to inject the desired interrupt vector at runtime.
- The implicit data structure contract is the stack/register layout matching `struct biosregs` from `boot.h`.

## Control Flow
- `intcall` first patches the interrupt byte if the requested vector differs from the last one used.
- It saves the current flags, segment registers, and general registers.
- It copies the caller-supplied input register block onto the stack, restores that full machine state, and executes the selected interrupt.
- After the interrupt returns, it captures the resulting state back onto the stack, restores C runtime invariants (`cld`, `ds`, `es`), optionally copies the output register block back to caller memory, and returns.

## Dependencies
- The function assumes the C side passes arguments in the exact order expected by the 16-bit calling convention used here.
- `boot.h` declares the `struct biosregs` shape that matches the copied register frame.

## Integration Points
- Early boot C files such as `a20.c` and `apm.c` invoke BIOS services exclusively through this wrapper.
- It is linked into the setup binary by `boot/Makefile`.

## Risks
- Self-modifying code and hand-built register frames are fragile by nature.
- Any mismatch between this file and `struct biosregs` would corrupt BIOS calls silently.
- Because it re-establishes C environment invariants manually, small assembly changes can break unrelated early boot code.

## Test/Build Signals
- Successful assembly into the 16-bit setup binary is the build signal.
- Runtime validation is indirect: BIOS-dependent features such as A20 BIOS enablement and APM probing only work if this wrapper preserves state correctly.
