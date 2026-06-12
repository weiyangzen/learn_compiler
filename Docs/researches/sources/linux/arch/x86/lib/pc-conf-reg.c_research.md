# Research: sources/linux/arch/x86/lib/pc-conf-reg.c

## Purpose
Defines the global raw spinlock that serializes access to legacy PC configuration register space accessed indirectly through ports `0x22` and `0x23`.

## Important APIs/Data Structures
The only concrete symbol is `pc_conf_lock`, declared with `DEFINE_RAW_SPINLOCK()`. The accompanying comment documents the hardware model: indirect addressing used by MP-spec systems, Cyrix CPUs, and some chipsets.

## Control Flow
There is no runtime logic in this file. Its role is to instantiate a lock object that other code can reference when touching the shared configuration address/data ports.

## Dependencies
Depends on `<linux/spinlock.h>` and the declaration contract in `<asm/pc-conf-reg.h>`.

## Integration Points
This file is purely infrastructural. Any code performing indexed access to the PC configuration register pair can share this lock to avoid interleaving address and data cycles.

## Risks
Because the file only provides the lock, correctness depends entirely on external callers actually taking it. If some paths bypass `pc_conf_lock`, the indirect register window can be corrupted by overlapping accesses.

## Test/Build Signals
No tests or runtime checks are present. The build signal is simply successful symbol definition for consumers of `pc_conf_lock`.
