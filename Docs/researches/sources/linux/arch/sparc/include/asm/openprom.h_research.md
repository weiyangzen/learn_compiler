# Research: sources/linux/arch/sparc/include/asm/openprom.h

## Purpose
Defines the raw OpenPROM/OBP data structures, device-operation vectors, memory lists, boot arguments, and device-tree property record layouts used by SPARC firmware interfaces.

## Important APIs/Data Structures
- PROM magic `LINUX_OPPROM_MAGIC`.
- Firmware vector structs: `linux_dev_v0_funcs`, `linux_dev_v2_funcs`, `linux_romvec`, and `linux_nodeops`.
- Boot/memory structs: `linux_mlist_v0`, `linux_mem_v0`, `linux_arguments_v0`, `linux_bootargs_v2`.
- Device-tree property structs: `linux_prom_registers`, `linux_prom64_registers`, `linux_prom_irqs`, `linux_prom_ranges`, `linux_prom_pci_registers`, `linux_prom_pci_ranges`, `linux_prom_pci_intmap`, and `linux_prom_pci_intmask`.

## Control Flow
Firmware-facing code receives a `linux_romvec` or equivalent PROM entry structure from boot firmware, then uses the embedded function tables and node operations to traverse devices, map memory, perform console I/O, or manage CPUs.

## Dependencies
- Includes `<linux/of.h>`.
- Serves as the structure-definition layer beneath `oplib_32.h` and `oplib_64.h`.

## Integration Points
Boot argument parsing, PROM console, CPU start/stop, device-tree traversal, early memory discovery, and PROM-assisted device probing all depend on these layouts.

## Risks
This is an ABI-definition header: structure layout must match firmware exactly. Any field drift breaks early boot or PROM calls before higher-level recovery is available.

## Test/Build Signals
Build signal is successful PROM library compilation. Runtime signals are correct early boot interaction with firmware and accurate device-tree/property decoding.
