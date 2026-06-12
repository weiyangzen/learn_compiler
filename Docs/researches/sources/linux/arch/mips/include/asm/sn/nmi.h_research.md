# Research: sources/linux/arch/mips/include/asm/sn/nmi.h

## Purpose
This header defines the SGI SN non-maskable interrupt launch structure and the saved-register layout used for per-CPU NMI handling in low node memory.

## Important APIs/Data Structures
The primary types are `nmi_t` and `struct reg_struct`. `nmi_t` stores a magic, flags, function pointer, complement pointer, call parameter, and global-master flag for NMI-driven remote execution. `reg_struct` captures a full GPR array plus status, cause, EPC, bad virtual address, error EPC, cache-error state, and the NMI status register. The header also publishes fixed offsets for every `reg_struct` member, `NMI_MAGIC`, `NMI_SIZEOF`, and field offsets for the NMI control structure itself.

## Control Flow
The comments define the control protocol: a master CPU writes the target CPU’s NMI structure, the slave checks the complemented address, executes the requested routine and optional rendezvous logic, and the master does not wait for completion. The register-save layout supports the parallel control flow in which NMI entry code snapshots machine state into low memory for later analysis or recovery.

## Dependencies
The file depends on `asm/sn/addrs.h` for placement/addressing context and on platform code elsewhere to locate the fixed low-memory save areas. The assembly offsets make it explicitly shared between C and hand-written assembly.

## Integration Points
Low-level NMI handlers, crash/debug support, and CPU rendezvous or stop-the-world paths on SGI SN hardware integrate through these structures. `sn0/kldir.h` defines the fixed offsets for NMI register and eframe save areas, so this header is part of that low-memory contract.

## Risks
NMI paths are among the least forgiving code in the system. The complement-pointer validity check, fixed offsets, and register ordering all need to remain exact. Because the structure is used by both PROM and kernel contexts, any layout drift can break debug or recovery flows in ways that are hard to diagnose.

## Test/Build Signals
Build signal: successful assembly/C compilation of NMI handlers and save-area consumers. Runtime signals would be correct NMI-triggered control transfer, accurate saved-register dumps, and reliable post-NMI diagnostics or rendezvous behavior.
