# Research: sources/linux/arch/parisc/include/asm/signal.h

## Purpose
Top-level PARISC signal header that layers architecture-specific signal context over the uapi definitions.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
No runtime flow; C code sees `sigcontext` details while assembly-only consumers avoid them.

## Dependencies
Direct include dependencies: `uapi/asm/signal.h`, `asm/sigcontext.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Included by signal delivery, syscall, and userspace ABI code.

## Risks
Signal ABI regressions propagate quickly because many core paths include this header.

## Test/Build Signals
Signals are clean builds and correct signal delivery/return behavior.
