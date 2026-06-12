# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/d71/d71_dev.c

## Purpose
This file implements the D71-family chip backend for the generic Komeda driver. It identifies supported products, initializes format capabilities, enumerates hardware blocks, handles interrupts, manages opmodes and TBU/IOMMU transitions, and exposes chip callbacks through `struct komeda_dev_funcs`.

## Important APIs/data structures
The main exported API is `d71_identify()`. Internal callbacks include `d71_enum_resources()`, `d71_irq_handler()`, `d71_enable_irq()`, `d71_disable_irq()`, `d71_on_off_vblank()`, `d71_change_opmode()`, `d71_flush()`, `d71_connect_iommu()`, `d71_disconnect_iommu()`, and `d71_init_fmt_tbl()`. It fills `struct d71_dev`, `struct d71_pipeline`, `struct komeda_chip_info`, and the D71 `komeda_format_caps` table.

## Control flow
Probe calls `d71_identify()`, which reads `GLB_CORE_ID`, accepts D71/D32/Linlon D6 products, fills chip metadata, and returns `d71_chip_funcs`. Generic device creation then invokes `init_format_table()` and `enum_resources()`. Enumeration resets GCU, reads global/peripheral configuration, allocates generic pipelines with D71 private size, marks standalone disable components, scans hardware blocks, and dispatches each block to `d71_probe_block()`. Interrupt flow reads `GLB_IRQ_STATUS`, decodes GCU flip/error events, then per-pipeline LPU/CU/DOU events and clears raw status registers.

## Dependencies
It depends on `d71_dev.h`, `d71_regs.h`, `malidp_io.h`, DRM format/rotation definitions, and `malidp_utils.h` polling helpers. It calls generic Komeda pipeline creation and uses `komeda_dev->chip_data`.

## Integration points
This is the chip-specific implementation behind generic `komeda_dev_funcs`. Generic KMS calls its IRQ, vblank, flush, opmode, IOMMU, and dump callbacks; component enumeration delegates to `d71_component.c`.

## Risks
Reset and opmode changes poll hardware with fixed retry ranges, so slow hardware can fail probe or modeset. IRQ handling assumes two possible pipelines and populated block register bases. TBU connect returns failure when the hardware lacks integrated TBU, and callers log but continue. Format table restrictions, especially AFBC and rotation handling, directly affect framebuffer and plane validation.

## Test/build signals
Build signals include successful link of `d71_identify`, `d71_pipeline_funcs`, and D71 component symbols. Runtime signals include a probe log identifying the product, successful resource enumeration, interrupts producing Komeda events, valid debugfs dumps, and successful modeset/flip/writeback paths.
