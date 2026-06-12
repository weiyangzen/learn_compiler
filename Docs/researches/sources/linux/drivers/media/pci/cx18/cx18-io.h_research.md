# Research: sources/linux/drivers/media/pci/cx18/cx18-io.h

## Purpose
This header defines cx18 MMIO access helpers for raw device memory, normal endian-aware I/O, encoder memory, register space, interrupt masks, and page selection. It centralizes the driver's defensive write/readback policy.

## Important APIs/Data Structures
Inline helpers include `cx18_raw_readl/writel`, `cx18_readl/writel`, `cx18_writel_expect`, byte/word variants, `cx18_memcpy_fromio`, register helpers (`cx18_read_reg`, `cx18_write_reg*`), and encoder memory helpers (`cx18_read_enc`, `cx18_write_enc`). Non-inline declarations include `cx18_memset_io()`, SW1/SW2 IRQ enable/disable helpers, `cx18_sw2_irq_disable_cpu()`, and `cx18_setup_page()`.

## Control Flow
Write helpers retry up to `CX18_MAX_MMIO_WR_RETRIES` and verify by reading back the written or masked expected value. Read helpers do not retry. Register-space helpers offset through `cx->reg_mem`, while encoder-memory helpers offset through `cx->enc_mem`.

## Dependencies
It includes `cx18-driver.h` for `struct cx18`, retry counts, and MMIO pointers. It relies on Linux `readl/writel` and raw accessors.

## Integration Points
All hardware-facing files in this subset use these helpers for firmware loading, GPIO, I2C, IRQ, mailbox, power/memory, A/V firmware, and debug register ioctls.

## Risks
The retry policy assumes readback is a valid confirmation for most writes; `_noretry` variants bypass that and must be used only when required. `cx18_writel_expect()` masks `0xffffffff` readbacks specially, so misuse can hide bus faults.

## Test/Build Signals
Build validates inline visibility. Runtime confidence comes from fewer firmware/MMIO mismatch logs, successful register programming under retry, and stable interrupt/memory behavior.
