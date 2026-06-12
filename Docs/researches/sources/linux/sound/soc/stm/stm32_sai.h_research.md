# Research: sources/linux/sound/soc/stm/stm32_sai.h

## Purpose

This header is the shared register and capability contract for the STM32 SAI ALSA SoC drivers. It defines the common SAI global register, sub-block register offsets, bit fields, hardware ID/version fields, synchronization values, and the parent-instance data structures consumed by the sub-block driver.

## Important APIs/data structures

- `STM_SAI_GCR`, `STM_SAI_CR1_REGX`, `STM_SAI_CR2_REGX`, `STM_SAI_FRCR_REGX`, `STM_SAI_SLOTR_REGX`, `STM_SAI_IMR_REGX`, `STM_SAI_SR_REGX`, `STM_SAI_CLRFR_REGX`, and `STM_SAI_DR_REGX` describe the common and per-sub-block MMIO layout.
- `SAI_XCR1_*`, `SAI_XCR2_*`, `SAI_XFRCR_*`, `SAI_XSLOTR_*`, `SAI_XIMR_*`, `SAI_XSR_*`, and `SAI_XCLRFR_*` are the masks and setters used to configure direction, master/slave mode, protocol, data size, synchronization, DMA, frame layout, slots, interrupts, and status clearing.
- `SAI_PDMCR_*` and `SAI_PDMDLY_*` cover PDM microphone support on capable SAI instances.
- `SAI_HWCFGR_*`, `SAI_VERR_*`, `SAI_IDR_ID_MASK`, `SAI_SIDR_ID_MASK`, and `SAI_IPIDR_NUMBER` support hardware capability/version discovery.
- `enum stm32_sai_syncout` identifies no sync, sync-out A, or sync-out B.
- `struct stm32_sai_conf` stores hardware callbacks/capabilities: parent clock resolver, version, FIFO size, SPDIF/PDM support, and DMA burst limitation.
- `struct stm32_sai_data` stores parent-instance state shared with child sub-blocks: platform device, base address, bus/parent clocks, detected config, IRQ, synchronization callback, and cached GCR.

## Control flow

The header has no runtime control flow. Its definitions drive control flow in the STM32 SAI implementation: platform probe fills `struct stm32_sai_data`, sub-block drivers test capability macros such as `STM_SAI_IS_F4()` and `STM_SAI_HAS_SPDIF_PDM()`, and register helpers use the masks/setters when applying ALSA DAI configuration.

## Dependencies

The header depends on `linux/bitfield.h` for `GENMASK`, `BIT`, and `FIELD_GET` support. It also assumes Linux kernel declarations for `struct platform_device`, `struct clk`, `struct device_node`, and `void __iomem`, supplied by including C files.

## Integration points

The main integration point is `stm32_sai_sub.c`, which consumes nearly every register offset and bit definition for regmap access, clock setup, TDM/SPDIF configuration, IRQ handling, and suspend/resume cache management. Parent SAI instance code outside this work item is expected to populate `stm32_sai_data`, expose the shared IRQ, and provide `set_sync` for global synchronization routing.

## Risks

- Register macros are low-level ABI with the hardware; an incorrect shift, mask, or width silently misconfigures audio framing, DMA, or clocks.
- Version-sensitive macros such as `SAI_XCR1_MCKDIV_WIDTH()` and `STM_SAI_IS_F4()` affect divider range and register availability.
- PDM/SPDIF feature detection is capability-driven; consumers must not use PDM registers or SPDIF mode unless `has_spdif_pdm` is true.
- `struct stm32_sai_data` is shared by parent and sub-block drivers, so layout or semantic changes require coordinated updates.

## Test/build signals

Useful build signals are successful compilation of STM32 SAI drivers that include this header, especially `stm32_sai_sub.c`. Runtime validation is indirect: probe should report correct SAI version/capabilities, playback/capture should configure CR/FRCR/SLOTR fields correctly, and IRQ/status clearing should operate without spurious overrun/underrun or sync errors.
