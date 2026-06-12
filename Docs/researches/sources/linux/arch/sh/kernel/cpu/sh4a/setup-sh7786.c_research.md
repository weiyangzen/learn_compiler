# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7786.c

## Purpose
Provides the SH7786 platform description: six serial ports, four TMU blocks, one DMA engine, USB EHCI/OHCI setup, SMP-aware interrupt-controller data with subgroups, external IRQ/IRL mode handling, and device registration that can de-multiplex SCIF1 interrupts dynamically.

## Important APIs/Data Structures
- Serial resources cover `scif0-5`, with `scif1_demux_resources[]` acting as a placeholder array for split interrupt lines when subgroup lookup succeeds.
- `dmac0_channels[]` and `dma0_platform_data` describe the SH7786 DMA engine.
- `sh7786_vectors[]`, `sh7786_mask_registers[]`, `sh7786_prio_registers[]`, and `sh7786_subgroups[]` define a richer interrupt controller that includes SMP distribution registers and a SCIF1 subgroup for TXI/BRI/RXI/ERI demux.
- `sh7786_usb_setup()` programs USB PHY/PLL registers and polls `USBST` before releasing PHY reset.

## Control Flow
`plat_irq_setup()` masks external lines, defaults to IRL mode, and registers `sh7786_intc_desc`. `sh7786_devices_setup()` then calls `sh7786_usb_setup()`, looks up subgroup IRQs with `intc_irq_lookup()`, rewrites `scif1_device` to use the demultiplexed resource array when available, registers the early devices, and finally registers the late devices (`dma0`, EHCI, OHCI). `plat_irq_setup_pins()` still allows the board to switch external lines into IRQ or IRL modes with optional controller masking.

## Dependencies
Depends on SH serial, timer, DMA, interrupt, USB host, and platform-device support. The interrupt tables also use SH SMP/balancing helpers such as `INTC_SMP_BALANCING()` and subgroup definitions.

## Integration Points
Integrates with `sh-sci`, `sh-tmu`, `sh-dma-engine`, EHCI/OHCI USB host drivers, and the SH interrupt subsystem. The SCIF1 demux path is a notable integration point between the INTC subgroup model and serial resource publication.

## Risks
USB initialization is hardware-sequenced and timeout-based; if the PHY/PLL status bits change semantics, USB host support fails before device registration. The dynamic SCIF1 resource rewrite depends on `intc_irq_lookup()` succeeding, so subgroup naming or descriptor drift could silently collapse back to multiplexed IRQ handling.

## Test/Build Signals
Build signal is successful SH7786 platform compilation. Runtime signals include successful USB PHY bring-up, correct SCIF1 interrupt demux when subgroup lookup works, early serial/timer availability, and proper interrupt distribution on SMP-capable SH7786 systems.
