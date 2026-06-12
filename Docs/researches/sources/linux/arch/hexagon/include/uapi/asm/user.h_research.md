# Research: sources/linux/arch/hexagon/include/uapi/asm/user.h

## Purpose
This UAPI header defines the register layout exported to user space in ELF core dumps and similar debugging interfaces. It is described as a rearranged subset of `pt_regs`, tuned for consumers such as libc and GDB rather than for trap-entry storage.

## Important APIs/Data Structures
`struct user_regs_struct` enumerates `r0` through `r31`, loop registers `sa0/lc0` and `sa1/lc1`, modifier registers `m0/m1`, status fields `usr` and `p3_0`, pointer registers `gp/ugp`, and fault/PC fields `pc`, `cause`, and `badva`, plus `cs0`, `cs1`, and padding. The comment that it is a subset of `pt_regs` is important because it explains why ptrace and signal code perform explicit mapping instead of raw structure copies.

## Control Flow
There is no runtime flow in this file, but the field order controls how register snapshots are copied into core dumps and ptrace regsets. Because external debuggers read this format directly, the structure is part of the stable user ABI.

## Dependencies
The file is self-contained and does not include other headers. Its semantics nevertheless depend on consistency with the saved-kernel-register format defined in `registers.h` and on architecture-version expectations around `cs0/cs1`.

## Integration Points
`kernel/ptrace.c` uses offsets into `struct user_regs_struct` to define the general register set view, while `include/uapi/asm/sigcontext.h` embeds the entire struct in `struct sigcontext`. KGDB register definitions in `kernel/kgdb.c` also need to stay logically aligned with this user-visible numbering.

## Risks
Any field reorder or semantic mismatch with the actual saved register state would break ptrace, core dumps, and debugger tooling. The architecture-version note on `cs0/cs1` is a compatibility risk if newer or older cores disagree about availability.

## Test/Build Signals
Compile-time signals come from ptrace and signal code consuming this definition. Runtime issues would surface as wrong debugger register views, malformed core dumps, or bad signal context restoration.
