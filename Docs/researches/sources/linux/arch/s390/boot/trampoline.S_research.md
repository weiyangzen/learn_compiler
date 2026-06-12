# Research: sources/linux/arch/s390/boot/trampoline.S

## Purpose
This file provides a dedicated symbol for the final PSW handoff into the decompressed kernel. Its implementation is intentionally trivial, but the separate symbol is useful for debugging and tooling.

## Important APIs/Data Structures
The sole exported symbol is jump_to_kernel. The ABI is simple: register r2 points at a PSW to load, and the routine executes lpswe from that address.

## Control Flow
Control flow is one instruction long from the logical point of view: load the supplied PSW and never return. There is no branching, setup, or cleanup in the trampoline itself.

## Dependencies
It depends on linux linkage macros and on callers constructing a valid PSW image. The surrounding boot image also references the symbol from ipl_data.c so debugger tooling can locate it easily.

## Integration Points
startup.c uses jump_to_kernel for the final transition, and ipl_data.c stores the symbol in a saved PSW slot so GDB lx-symbols can find it without loading decompressor symbols.

## Risks
The code is too small for algorithmic bugs, but it is highly sensitive to ABI misuse: a bad PSW pointer or malformed PSW will immediately transfer control incorrectly. Because it never returns, there is no recovery path.

## Test/Build Signals
Build-time signals are just symbol export and assembly success. Runtime validation is binary: the boot path either reaches the decompressed kernel correctly or fails at the final control transfer.
