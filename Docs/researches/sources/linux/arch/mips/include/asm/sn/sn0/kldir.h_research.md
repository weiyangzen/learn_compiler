# Research: sources/linux/arch/mips/include/asm/sn/sn0/kldir.h

## Purpose
This header supplies the IP27-specific low-memory directory layout and fixed offsets for launch, NMI, GDA, error, symmon-stack, and free-memory regions within each node.

## Important APIs/Data Structures
The file defines no C structs of its own, but it provides the platform-specific constants that populate generic KLDIR entries: offsets, sizes, counts, and strides for launch arrays, KLCONFIG, NMI structures, PI error areas, symmon stacks, GDA, and kernel NMI save areas. It also includes a long explanatory memory-map comment that distinguishes boot-only upper memory from permanent low-memory regions.

## Control Flow
There is no executable logic. The control model is location-based: firmware or the kernel reads these constants, populates or interprets KLDIR entries, and then finds the relevant per-node areas by fixed offset. Some definitions are guarded by `PROM` because only the PROM should use those boot-time values directly.

## Dependencies
The header is included from the generic `asm/sn/kldir.h` when `CONFIG_SGI_IP27` is enabled. Many other SN boot headers in this subset rely on the offsets defined here, including `launch.h`, `nmi.h`, and `gda.h`.

## Integration Points
Early boot, PROM handoff, kernel NMI save-area discovery, and launch/NMI control blocks all integrate through these fixed offsets. It is the IP27-specific numeric backing for the more generic directory-entry format in `asm/sn/kldir.h`.

## Risks
This is raw low-memory ABI. Overlap or offset drift would corrupt multiple unrelated control structures. The header also documents both boot-only and permanent regions, so changes require careful reasoning about lifetime and ownership of the memory map.

## Test/Build Signals
Build signal: successful assembly/C compilation of IP27 boot and directory code using these offsets. Runtime signals are correct discovery and use of launch, NMI, GDA, and KLCONFIG areas in node-local low memory.
