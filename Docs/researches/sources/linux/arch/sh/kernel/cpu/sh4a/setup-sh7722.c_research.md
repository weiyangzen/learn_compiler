# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7722.c

## Purpose
Provides the main SH7722 platform description, including DMA engine topology, serial/RTC/USB/I2C/UIO/timer/SIU devices, early-device registration, interrupt-controller tables, and a secondary memory-node setup for URAM.

## Important APIs/Data Structures
- `sh7722_dmae_slaves[]`, `sh7722_dmae_channels[]`, `ts_shift[]`, and `dma_platform_data` describe the SH DMA engine configuration and transfer-size encoding.
- The file defines platform devices for DMA, `scif0-2`, RTC, USB function, I2C, VPU, VEU, JPU, CMT, TMU0, and SIU.
- `sh7722_devices[]` and `sh7722_early_devices[]` control late versus early publication.
- `vectors[]`, `groups[]`, `mask_registers[]`, `prio_registers[]`, `sense_registers[]`, `ack_registers[]`, and `intc_desc` describe the interrupt controller.

## Control Flow
`plat_early_device_setup()` exposes the early serial and timer devices. `sh7722_devices_setup()` prepares memory windows for VPU/VEU/JPU and registers the full device table. `plat_irq_setup()` installs the SH7722 interrupt descriptor, and `plat_mem_setup()` adds the URAM range as bootmem node 1 via `setup_bootmem_node()`.

## Dependencies
Depends on SH DMA, serial, timer, interrupt, SIU, USB, and UIO subsystems, along with generic platform-device infrastructure. The DMA descriptions rely on constants from `<cpu/dma-register.h>` and `<cpu/sh7722.h>`.

## Integration Points
Integrates board boot with `sh-dma-engine`, `sh-sci`, `sh-rtc`, `m66592` USB function support, `i2c-sh_mobile`, UIO media drivers, SIU audio support, and the SH INTC framework. The memory-node hook also connects the platform to SH bootmem initialization.

## Risks
The file embeds a lot of SoC topology in static tables; wrong DMA channel metadata, IRQ vectors, or resource sizes would only show up during device probe or interrupt use. The explicit URAM node registration means memory-map mistakes could affect allocator behavior beyond individual devices.

## Test/Build Signals
Build signal is successful SH7722 platform compilation. Runtime signals are early console/timer availability, correct DMA-engine probe, working USB/I2C/media/audio devices, proper interrupt delivery, and visible node-1 bootmem registration for the URAM range.
