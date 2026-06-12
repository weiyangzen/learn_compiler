# Research: sources/linux/arch/x86/include/asm/umip.h

## Purpose
Declares the x86 UMIP exception-fixup hook used to emulate or recover from restricted user-mode access to sensitive instructions when `CONFIG_X86_UMIP` is enabled.

## Important APIs/Data Structures
The entire API surface is `fixup_umip_exception(struct pt_regs *regs)`, which is real under `CONFIG_X86_UMIP` and a stub returning `false` otherwise.

## Control Flow
Exception-handling code calls `fixup_umip_exception()` when an instruction fault may have been caused by UMIP restrictions. A `true` result means the helper repaired the faulting context; a `false` result means normal exception handling should continue.

## Dependencies
The file depends on `linux/types.h` and `asm/ptrace.h`, because the helper operates on saved register state. Runtime behavior depends on the architecture's UMIP emulation/fixup implementation elsewhere.

## Integration Points
It integrates into general-protection or invalid-op style exception paths that need to special-case UMIP-restricted instructions for compatibility. The stub form keeps those call sites buildable when UMIP support is disabled.

## Risks
This is a narrow but sensitive interface because it can rewrite live register state after an exception. Incorrect fixups would either hide genuine faults or resume execution with corrupted context.

## Test/Build Signals
`CONFIG_X86_UMIP` is the main build signal. Runtime validation would involve UMIP-triggering user instructions and confirming that supported compatibility cases are fixed up while unsupported cases still fault normally.
