# Research: sources/linux/arch/mips/loongson64/init.c

## Purpose
- Owns early Loongson64 bring-up, including firmware-mode selection, early bridge configuration, memory discovery, ISA I/O reservation, SMP registration, and NMI vector setup.

## Important APIs/Data Structures
- `prom_init()` distinguishes DTB versus LEFI firmware, sets the I/O port base, performs early bridge-specific `node_id_offset` setup, initializes memory, configures early UART0 printk, and registers `loongson3_smp_ops`.
- `szmem()` decodes LEFI memory-map entries into memblock additions and reservations, including VBIOS reservation.

## Control Flow
- The boot path chooses the firmware interface, runs the relevant environment parser, applies bridge-specific early config, initializes NUMA or flat memory, enables early console output, and defers IRQ setup to `arch_init_irq()` where logic PIO ISA ranges are reserved before `irqchip_init()`.

## Dependencies
- Consumes firmware decoding from `env.c`, optional NUMA setup from `numa.c`, DT parsing helpers, and platform-specific early config callbacks stored in `loongson_sysconf`.

## Integration Points
- This file is the Loongson64 equivalent of platform `prom_init()`, feeding DMA, timekeeping, SMP, IRQ chip setup, and device-tree-based discovery.

## Risks
- Any bug here is catastrophic because memory map, `node_id_offset`, early console, and IRQ substrate are all established before generic subsystems can compensate.

## Test/Build Signals
- Healthy signals include correct early console on both 64R and non-64R parts, valid memblock logging, and successful IRQ chip initialization.
