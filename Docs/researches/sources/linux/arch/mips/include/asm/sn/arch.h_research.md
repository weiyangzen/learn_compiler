# Research: sources/linux/arch/mips/include/asm/sn/arch.h

## Purpose
This header exposes a few top-level SGI SN architecture identity helpers, mainly translating CPU indices into NASIDs and slices and defining invalid sentinel values for topology identifiers.

## Important APIs/Data Structures
The meaningful API is a compact set of macros: `cputonasid(cpu)`, `cputoslice(cpu)`, `INVALID_NASID`, `INVALID_PNODEID`, `INVALID_MODULE`, and `INVALID_PARTID`. The header also pulls in platform-specific architecture extensions through `asm/sn/sn0/arch.h` when building for IP27.

## Control Flow
There is no runtime function body. The control path is compile-time inclusion of SN0-specific definitions under `CONFIG_SGI_IP27`, while the mapping macros simply index the external `sn_cpu_info` array at runtime.

## Dependencies
It depends on `<linux/types.h>`, `<asm/sn/types.h>`, and the presence of `sn_cpu_info` plus the `p_nasid` and `p_slice` fields in that array’s element type. The invalid sentinels rely on the typedef widths from `asm/sn/types.h`.

## Integration Points
Other SN headers and platform code use these macros to move between Linux CPU numbering and SGI hardware topology naming. `addrs.h` in this subset uses `cputoslice(smp_processor_id())` for UALIAS behavior, so this header is part of the core topology plumbing.

## Risks
Because the mapping is just an unchecked array access, correctness depends entirely on `sn_cpu_info` being initialized consistently. The header is thin, but if its sentinel values or mapping macros drift from the real topology model, many other SGI SN subsystems would be affected.

## Test/Build Signals
Build signal: successful compilation of SGI SN topology and address-management code. Runtime signals are correct CPU-to-node and CPU-to-slice translations during NUMA setup, interrupt routing, and node-local alias calculations.
