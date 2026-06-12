# Research: sources/linux/arch/xtensa/include/uapi/asm/signal.h

## Purpose
- Defines the Xtensa userspace signal-number namespace, signal-set layout, `sigaction`, and alternate-stack ABI pieces.

## Important APIs/Data Structures
- `_NSIG`, `sigset_t`, the signal number constants, `SA_RESTORER`, `MINSIGSTKSZ`, `SIGSTKSZ`, `struct sigaction`, and `stack_t`.

## Control Flow
- The file exposes the full userspace signal ABI and pulls in generic signal flag definitions after establishing Xtensa-specific sizes and numbering.

## Dependencies
- Depends on `linux/types.h` and `asm-generic/signal-defs.h`.

## Integration Points
- Shared by libc, applications, and the kernel's signal-frame setup and restoration code.

## Risks
- Signal-number or structure-layout changes are userspace ABI breaks with very wide blast radius.

## Test/Build Signals
- Build signal is correct exported headers for libc.
- Runtime signals are proper signal-handler installation, altstack behavior, and restore-trampoline operation.
