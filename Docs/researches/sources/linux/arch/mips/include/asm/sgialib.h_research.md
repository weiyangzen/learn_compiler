# Research: sources/linux/arch/mips/include/asm/sgialib.h

## Purpose
This header defines the Linux-facing SGI ARCS firmware library interface. It wraps PROM console, memory descriptor, command-line, and file-operation services used during early SGI platform boot.

## Important APIs/Data Structures
Important globals are `romvec` and `prom_flags`. Key APIs include `prom_getchar`, `prom_getmdesc`, `prom_meminit`, `prom_identify_arch`, `ArcGetEnvironmentVariable`, `prom_init_cmdline`, `ArcRead`, `ArcWrite`, `ArcEnterInteractiveMode`, and `ArcGetDisplayStatus`. It also defines PROM-related flags and null sentinels such as `PROM_NULL_MDESC` and `PROM_NULL_COMPONENT`.

## Control Flow
The implied early-boot flow is: identify the architecture, parse firmware-provided memory descriptors, initialize the kernel command line from ARCS arguments, and use firmware console or file services as needed before the full Linux driver stack exists. `prom_flags` influences how those services are used, for example whether the PROM console is kept as the active console.

## Dependencies
The header depends on `linux/compiler.h` and on the ARCS type and firmware-layout definitions in `asm/sgiarcs.h`.

## Integration Points
This file is the convenience layer between SGI-specific boot code and the raw ARCS firmware vector table. It packages the firmware primitives needed to bootstrap memory discovery, command-line setup, console I/O, and display status probing.

## Risks
The main risk is firmware coupling. These interfaces assume a working ARCS environment and correct `romvec` initialization, so they are only meaningful on the SGI firmware path and fragile outside it.

## Test/Build Signals
Build signals come from successful linkage against PROM helper implementations. Runtime signals would include readable firmware environment variables, correct memory-descriptor iteration, and working early console/file I/O through the ARCS vector.
