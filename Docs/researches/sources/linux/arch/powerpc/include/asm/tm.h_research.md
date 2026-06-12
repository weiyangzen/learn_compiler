# Research: sources/linux/arch/powerpc/include/asm/tm.h

## Purpose
Transactional-memory state save, reclaim, and recheckpoint declarations for PowerPC TM-capable CPUs. The header comment frames it as Transactional memory support routines to reclaim and recheckpoint transactional process state.

## Important APIs/Data Structures
Key callable entry points include `tm_reclaim`, `tm_reclaim_current`, `tm_recheckpoint`, `tm_save_sprs`, `tm_restore_sprs`. Its direct include surface ties it to `uapi/asm/tm.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `tm_reclaim`, `tm_reclaim_current`, `tm_recheckpoint`, `tm_save_sprs`, `tm_restore_sprs`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `uapi/asm/tm.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `tm_reclaim`, `tm_reclaim_current`, `tm_recheckpoint`, `tm_save_sprs`, `tm_restore_sprs`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `tm_reclaim`, `tm_reclaim_current`, `tm_recheckpoint`, `tm_save_sprs`.
