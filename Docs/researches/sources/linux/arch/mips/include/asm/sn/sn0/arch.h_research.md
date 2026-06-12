# Research: sources/linux/arch/mips/include/asm/sn/sn0/arch.h

## Purpose
This header defines a small set of IP27/SN0 architectural limits: maximum CPUs, NASIDs, regions, partitions, and per-node memory-slot counts.

## Important APIs/Data Structures
There are no structs or functions. The substantive content is the constant set `MAXCPUS`, `MAX_NASIDS`, `MAX_REGIONS`, `MAX_PARTITIONS`, `NASID_MASK_BYTES`, `MAX_MEM_SLOTS`, `SLOT_SHIFT`, `SLOT_MIN_MEM_SIZE`, and `CPUS_PER_NODE`.

## Control Flow
The only control path is compile-time selection of `MAX_MEM_SLOTS` based on `CONFIG_SGI_SN_N_MODE`. Everything else is a fixed architectural limit for the platform.

## Dependencies
The macros rely on earlier definitions such as `MAX_NUMNODES`, and are typically pulled in through `asm/sn/arch.h`. Their meaning is tied to the SN0 node topology and memory organization.

## Integration Points
Topology sizing, partition bookkeeping, NASID bitmaps, and memory-slot enumeration in SGI SN0 platform code all integrate through these constants. They are also part of the assumptions behind KLCONFIG sizing and GDA node tables elsewhere in this subset.

## Risks
Limit headers look simple, but changing them can invalidate static arrays, bitmaps, or layout assumptions in many places. The N-mode/M-mode split for memory slots is especially easy to overlook if new code assumes one fixed per-node capacity.

## Test/Build Signals
Build signal: successful compilation of SN0 topology and inventory code with array sizes and masks derived from these constants. Runtime signals are correct handling of the platform’s actual CPU, node, partition, and memory-slot limits.
