# Research: sources/linux/drivers/gpu/drm/xe/xe_memirq.c

## Purpose
`xe_memirq.c` implements memory-based interrupt reporting for Xe platforms, replacing or supplementing MMIO interrupt registers with GPU-written status/source bytes in a GGTT-mapped system-memory BO.

## Important APIs/Data Structures
Public APIs initialize memory IRQ pages, return GGTT pointers for source/status/mask pages, configure GuC self KLVs, reset/postinstall enable state, dispatch a single HWE, dispatch all tile events, and test whether GuC `SW_INT_0` is pending. `struct xe_memirq` stores the BO, iosys maps for source/status/mask regions, and an enabled flag.

## Control Flow
`xe_memirq_init()` exits if the device does not use memirq. Otherwise `memirq_alloc_pages()` creates a system, GGTT, UC, CPU-access BO sized to one 4 KiB layout or one layout per engine instance when MSI-X hardware reports to instance zero. It initializes maps and enables all 16 interrupt mask bits.

Handlers read source bytes, validate values against expected `0xff`, optionally clear them, then dispatch engine user interrupts or GuC interrupts. `xe_memirq_handler()` iterates HW engines on the tile and separately handles primary and media GuC source bits. GuC setup programs source/status addresses through `xe_guc_self_cfg64()`.

## Dependencies
The file depends on DRM managed allocation, Xe BO helpers, device and tile helpers, GT/GuC/hardware engine APIs, memirq types, tile logging, and GuC/IRQ register definitions.

## Integration Points
`xe_irq.c` calls reset, postinstall, tile-wide handler, and MSI-X default HWE handler paths. `xe_lrc.c` programs context images with source/status/mask GGTT addresses obtained from this module. GuC initialization calls `xe_memirq_init_guc()` when memory interrupts are used.

## Risks
The memory layout is hardware-defined and alignment is enforced with build-time checks. MSI-X changes pointer selection by engine instance, while non-MSI-X collapses to instance zero. Unexpected source/status byte values are ratelimited errors but still treated as events. `SW_INT_0` clearing is intentionally delayed to avoid VF recovery races.

## Test/Build Signals
Runtime signals include successful BO allocation, valid GGTT pointer programming in LRC and GuC, source/status bytes changing to `0xff` on interrupts, and engine/GuC handlers being called. Build-time checks validate source/status alignment.
