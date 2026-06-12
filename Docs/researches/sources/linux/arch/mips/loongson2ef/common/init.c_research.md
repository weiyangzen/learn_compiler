# Research: sources/linux/arch/mips/loongson2ef/common/init.c

## Purpose
- Owns early Loongson 2E/2F platform initialization before the generic MIPS kernel fully takes over.

## Important APIs/Data Structures
- `prom_init()` sequences firmware command line setup, machine-type detection, environment parsing, PCI I/O mapping, memory discovery, and UART base setup.
- `mips_nmi_setup()` copies the NMI exception vector into cached low memory and flushes the icache.

## Control Flow
- The boot path optionally remaps address-window configuration space, initializes firmware-derived state, maps PCI I/O, initializes memory, then installs the board NMI setup hook.

## Dependencies
- Consumes helpers from `fw_init_cmdline()`, `prom_init_machtype()`, `prom_init_env()`, `prom_init_memory()`, and `prom_init_uart_base()` provided by sibling common files.

## Integration Points
- Acts as the common entry point for 2E/2F boards, feeding later setup in IRQ, serial, time, and platform code.

## Risks
- A failure in the ordering here cascades into broken I/O port bases, missing memory regions, or unusable early console output.

## Test/Build Signals
- Early boot success requires valid command line parsing, a usable early UART, and no exceptions when PCI I/O space or address-window config is touched.
