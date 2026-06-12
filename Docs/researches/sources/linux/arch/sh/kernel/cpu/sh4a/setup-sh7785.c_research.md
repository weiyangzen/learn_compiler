# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7785.c

## Purpose
Defines the SH7785 platform: six serial ports, two TMU blocks, two DMA engines, early-device publication, a large interrupt-controller map, optional external IRQ/IRL pin modes, and URAM registration as bootmem node 1.

## Important APIs/Data Structures
- Device descriptors cover `scif0-5`, `tmu0-1`, and two DMAC instances with channel metadata in `sh7785_dmae0_channels[]` / `sh7785_dmae1_channels[]`.
- `sh7785_devices[]` and `sh7785_early_devices[]` control late versus early publication.
- The interrupt layout uses extensive vector, mask, and priority tables plus separate descriptors for IRQ and IRL external modes.
- `plat_mem_setup()` adds the URAM range `0xe55f0000-0xe5610000` as node 1.

## Control Flow
`plat_early_device_setup()` exposes the early serial/timer set. `sh7785_devices_setup()` registers the full device array. `plat_irq_setup()` masks external lines, forces IRL plus SH-4 mode defaults, and registers the core interrupt descriptor; `plat_irq_setup_pins()` reconfigures external pins based on board policy. Finally, `plat_mem_setup()` registers the secondary bootmem node for URAM.

## Dependencies
Depends on SH serial, DMA, timer, interrupt, and bootmem infrastructure, plus constants from `<cpu/dma-register.h>` and `<asm/mmzone.h>`.

## Integration Points
Integrates with `sh-sci`, `sh-tmu`, `sh-dma-engine`, and the SH INTC subsystem. The URAM node registration integrates the platform with low-level memory topology rather than only peripheral discovery.

## Risks
Static DMA and interrupt metadata must stay synchronized with hardware; otherwise DMA routing or IRQ delivery breaks with little compile-time help. The explicit node-1 registration means memory-map mistakes can affect allocator or NUMA-like behavior platform-wide.

## Test/Build Signals
Build signal is successful SH7785 platform compilation. Runtime signals include early serial/timer operation, working DMA probes, correct external interrupt mode behavior, and visible registration of the URAM node during memory setup.
