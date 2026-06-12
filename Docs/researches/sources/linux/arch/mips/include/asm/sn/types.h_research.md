# Research: sources/linux/arch/mips/include/asm/sn/types.h

## Purpose
This header centralizes a few SGI SN-specific typedefs for CPU, node, partition, module, and hardware-graph identifiers.

## Important APIs/Data Structures
The file defines `cpuid_t`, `nasid_t`, `partid_t`, `moduleid_t`, and `vertex_hdl_t`. The most semantically important type is `nasid_t`, described as the node ID in NUMA-as-ID space.

## Control Flow
There is no control flow. The only compile-time distinction is that the typedefs are hidden from assembler consumers.

## Dependencies
The header includes `<linux/types.h>` and relies on `dev_t` being available for `vertex_hdl_t`. It is a foundational dependency for many other SGI SN headers in this subset.

## Integration Points
Topology, address-mapping, interrupt, launch, GDA, and KLCONFIG code all integrate through these typedefs. They provide the common language used across the rest of the SN header family.

## Risks
Typedef headers look trivial, but width and signedness matter. Changing `nasid_t` or the partition/module types would ripple through address calculations, sentinel values, and on-memory structure layouts across SGI SN code.

## Test/Build Signals
Build signal: successful inclusion across the SN header stack and absence of type-mismatch warnings in topology-sensitive code. Runtime correctness is indirect and depends on the typedef widths matching the platform’s real identifier ranges.
