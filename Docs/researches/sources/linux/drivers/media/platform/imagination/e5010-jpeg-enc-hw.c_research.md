# Research: sources/linux/drivers/media/platform/imagination/e5010-jpeg-enc-hw.c

## Purpose
This file implements the low-level MMIO helper layer for the Imagination E5010 JPEG encoder. It hides register field writes, busy polling, reset sequencing, interrupt status/clear operations, and simple hardware configuration setters from the V4L2 driver.

## Important APIs/Data Structures
Internal helpers are `write_reg_field()` and `write_reg_field_not_busy()`. Public functions include IRQ enables, clock-gating controls, CRC enable, input source selection, luma/chroma/output address setters, output-size getter, image size setters, stride setters, subsampling/chroma-order setters, quantization table writes, reset, MMU bypass, interrupt status checks, interrupt clear helpers, output maximum size, and encode start.

## Control Flow
Most configuration setters call `write_reg_field_not_busy()`, which polls `JASPER_STATUS_OFFSET` until `JASPER_BUSY` clears, then updates the requested field. Reset asserts core reset, requests MMU soft reset, polls for MMU reset completion, warns on timeout, and finally asserts system reset. IRQ status functions read interrupt status bits; clear functions write interrupt clear bits; encode start sets the core start bit.

## Dependencies
The file includes Linux MMIO and polling APIs, device logging, `e5010-jpeg-enc-hw.h`, `e5010-core-regs.h`, and `e5010-mmu-regs.h`. It requires mapped `core_base` and `mmu_base` pointers supplied by the platform driver.

## Integration Points
`e5010-jpeg-enc.c` calls this layer during device initialization, per-job hardware programming, IRQ handling, QP table updates, error reset, runtime resume reinitialization, and output-size reporting. This separation keeps register details out of the V4L2 queue code.

## Risks
Busy polling is atomic and bounded at 50 ms; if hardware stays busy, callers see errors that can fail jobs or init. `e5010_hw_enable_manual_clock_gating()` ignores its `enable` argument and writes zero, which is intentional for current callers but surprising as an API. Address setters pass shift zero despite register field names documenting shifted base fields, so the caller/hardware contract should be verified against required address alignment. Reset fallback after MMU timeout may mask deeper MMU failures.

## Test/Build Signals
Build success requires all register constants from core/MMU headers. Runtime signals include successful `e5010_init_device()`, QP table writes, no busy-poll timeouts during per-frame programming, picture-done IRQ detection, output-address-error IRQ detection, and successful error recovery through reset.
