# Research: sources/linux/drivers/remoteproc/da8xx_remoteproc.c

## Purpose
This file implements the DA8xx/OMAP-L13x remoteproc driver for controlling the on-chip DSP. It loads firmware through the remoteproc framework, maps DSP internal memories, starts/stops the DSP with clock and reset controls, and handles ARM/DSP virtqueue interrupts through CHIPSIG registers.

## Important APIs and Data Structures
- Module parameter `da8xx_fw_name` selects the DSP firmware filename, defaulting through remoteproc behavior when absent.
- `struct da8xx_rproc_mem` records mapped internal memory with CPU, bus, DSP device address, and size.
- `struct da8xx_rproc` stores the `rproc`, mapped memories, DSP clock/reset handles, IRQ data, CHIPSIG registers, and boot address register.
- `da8xx_rproc_ops` supplies `.start`, `.stop`, and `.kick` callbacks to the remoteproc core.
- `handle_event()` and `da8xx_rproc_callback()` split threaded virtqueue processing from hard-IRQ CHIPSIG acknowledgement.

## Control Flow
Probe allocates an `rproc` named `dsp`, disables automatic recovery, marks it as not using an IOMMU, obtains clock and reset controls, initializes reserved memory for OF devices, maps internal memories named `l2sram`, `l1pram`, and `l1dram`, gets the IRQ and IRQ chip data, maps `chipsig` and `host1cfg`, requests a threaded IRQ, asserts DSP reset, and registers the remote processor.

Start validates that the boot address is 1 KiB aligned, writes it to `HOST1CFG`, enables the DSP clock, and deasserts reset. Stop asserts reset and disables the clock. Kick writes `SYSCFG_CHIPSIG2` to interrupt the DSP. The IRQ callback checks `SYSCFG_CHIPSIG0`, clears it, manually acknowledges the level interrupt through the IRQ chip, and wakes the thread. The threaded handler polls virtqueues 0 and 1 with `rproc_vq_interrupt()`.

## Dependencies
- Remoteproc framework and `remoteproc_internal.h`.
- Clock and reset controllers for the DSP.
- Platform resources named `l2sram`, `l1pram`, `l1dram`, `chipsig`, and `host1cfg`.
- OF reserved memory/CMA support for device-tree systems.
- DA8xx interrupt controller behavior that requires manual acknowledgement after clearing CHIPSIG.

## Integration Points
- Kconfig symbol `DA8XX_REMOTEPROC` and Makefile object `da8xx_remoteproc.o` build this driver.
- OF compatible is `ti,da850-dsp`; platform driver name is `davinci-rproc`.
- Firmware loading and virtio/rpmsg handling are delegated to the remoteproc core.
- Reserved memory integration uses `of_reserved_mem_device_init()` and a devm cleanup action.

## Risks
- Error recovery is disabled, so firmware crashes do not trigger automatic recovery.
- The driver assumes exactly two virtqueues and polls both on every inbound interrupt.
- Manual `irq_ack()` depends on IRQ chip internals and level-interrupt behavior; incorrect IRQ data breaks interrupt clearing.
- Boot address alignment is enforced at start time and will reject otherwise valid-looking firmware load addresses.
- Missing or misnamed internal memory resources fail probe because all three memory regions are mandatory.

## Test and Build Signals
- Build requires `CONFIG_DA8XX_REMOTEPROC`, `CONFIG_REMOTEPROC`, `ARCH_DAVINCI_DA8XX`, and `DMA_CMA`.
- Probe tests should verify all named resources, reserved memory setup, reset assertion before `rproc_add()`, and IRQ request behavior.
- Runtime tests should cover firmware boot with a 1 KiB-aligned boot address, stop/reset behavior, virtqueue interrupts in both directions, and DSP kick delivery.
- Fault tests should confirm missing clock/reset/memory resources and invalid boot addresses return clear errors.
