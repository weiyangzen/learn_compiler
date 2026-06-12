# Research: sources/linux/arch/mips/loongson64/env.c

## Purpose
- Decodes Loongson64 boot firmware state, populates global system configuration, selects or fixes up a device tree, and exposes basic platform identity.

## Important APIs/Data Structures
- Global structures `loongson_sysconf`, `loongson_memmap`, `eboard`, `einter`, `especial`, `smp_group`, and chip register base arrays are initialized here.
- `prom_dtb_init_env()` chooses between firmware-provided and built-in DTBs; `prom_lefi_init_env()` parses LEFI boot parameter tables; `lefi_fixup_fdt()` patches UART clock-frequency properties in the selected DTB.

## Control Flow
- The LEFI path walks boot-parameter offsets, derives CPU/package topology, DMA coherency, restart/poweroff/suspend addresses, bridge type, workarounds, and a built-in DTB choice, then performs FDT serial fixups as needed.

## Dependencies
- Depends on firmware argument registers, `boot_param.h` table layouts, built-in DTB blobs, PCI host bridge ID probing, and Loongson revision/bridge constants.

## Integration Points
- Feeds nearly every other Loongson64 file: memory sizing in `init.c`/`numa.c`, timer setup in `time.c`, reset/PM hooks, SMP register bases, and sysfs board info.

## Risks
- This is a single point of truth for platform identity; wrong firmware offsets, bridge detection, or DTB choice cascade into memory, IRQ, console, DMA, and power-management failures.

## Test/Build Signals
- Boot logs should report DMA coherency, CPU clock, and bridge type, and the resulting DTB must expose working UARTs and devices.
