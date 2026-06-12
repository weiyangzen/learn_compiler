# Research: sources/linux/arch/mips/include/asm/mach-au1x00/prom.h

## Purpose
This header exposes the Alchemy PROM/bootloader handoff interface. It gives access to raw PROM argc/argv/envp state and declares helpers for deriving the kernel command line, environment variables, and Ethernet address data from firmware inputs.

## Important APIs/Data Structures
The important items are the exported globals `prom_argc`, `prom_argv`, `prom_envp` and the functions `prom_init_cmdline()`, `prom_getenv()`, and `prom_get_ethernet_addr()`.

## Control Flow
Early platform initialization reads the PROM argument and environment vectors, calls `prom_init_cmdline()` to build the kernel command line, and can query specific variables or Ethernet addresses through the helper functions before later board/device initialization proceeds.

## Dependencies
The header is self-contained but assumes a PROM implementation file provides the storage and helper logic. It is part of the early-boot path and therefore couples to platform startup code rather than ordinary driver probe.

## Integration Points
It integrates firmware-provided boot parameters into the kernel command line and board-network configuration. Downstream consumers include machine setup code and Ethernet initialization that needs a bootloader-supplied MAC address.

## Risks
PROM data is fundamentally external and potentially malformed. The header also advertises raw global pointers, so consumers can bypass any validation that helper functions might provide.

## Test/Build Signals
Build validation is simple symbol resolution. Runtime signals are correct kernel command-line construction, successful environment lookup, and plausible Ethernet address extraction during early boot.
