# Research: sources/linux/arch/mips/alchemy/common/prom.c

## Purpose
This file provides early PROM/bootloader integration for Alchemy systems. It parses firmware arguments and environment variables, builds the initial kernel command line, establishes the first RAM memblock region, and extracts a bootloader-supplied Ethernet address when present.

## Important APIs/Data Structures
Global state is carried in `prom_argc`, `prom_argv`, and `prom_envp`.
The main APIs are `prom_init_cmdline()`, `prom_getenv()`, `prom_init()`, and `prom_get_ethernet_addr()`.
Helper routines `str2hexnum()` and `str2eaddr()` implement MAC-address parsing.

## Control Flow
`prom_init()` is the early entry point. It copies the firmware argument registers into globals, calls `prom_init_cmdline()` to concatenate boot arguments into `arcs_cmdline`, reads `memsize` from the environment, falls back to 64 MiB if it is absent or malformed, and seeds memblock with a single RAM range starting at physical address 0. Later, generic platform code can call `prom_get_ethernet_addr()`, which first checks `ethaddr` in the environment and then falls back to an `ethaddr=` token embedded in the command line.

## Dependencies
It depends on early boot globals such as `fw_arg0`..`fw_arg2`, memblock, `arcs_cmdline`, and standard string helpers.

## Integration Points
`platform.c` consumes `prom_get_ethernet_addr()` to seed MAC addresses. Board code provides `prom_putchar()` separately for early console output, but this file is the common firmware parsing layer that boards rely on during bring-up.

## Risks
The environment parser must handle both YAMON's `name`,`value` pair format and U-Boot's `name=value` strings, which is simple but easy to misread. The fallback 64 MiB RAM size can hide broken firmware configuration. MAC parsing also trusts the input format and performs only minimal validation.

## Test/Build Signals
This file is exercised extremely early, so symptoms show up as wrong boot arguments, wrong RAM sizing, or missing Ethernet addresses. Successful runtime behavior is often visible indirectly through `/proc/cmdline`, memory sizing, and MAC assignment.
