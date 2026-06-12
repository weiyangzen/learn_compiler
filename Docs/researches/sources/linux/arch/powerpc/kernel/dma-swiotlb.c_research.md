# Research: sources/linux/arch/powerpc/kernel/dma-swiotlb.c

## Purpose
Implements minimal PowerPC swiotlb enablement policy, primarily auto-enabling it when system RAM extends above 4GB.

## Important APIs/data structures
- Globals `ppc_swiotlb_enable` and `ppc_swiotlb_flags`.
- `swiotlb_detect_4g()`: boot-time detection helper.
- `check_swiotlb_enabled()`: `subsys_initcall` that either reports swiotlb configuration or tears it down.

## Control flow
- `swiotlb_detect_4g()` sets `ppc_swiotlb_enable` if the top of DRAM exceeds 32-bit addressing.
- During subsystem init, `check_swiotlb_enabled()` prints swiotlb info when enabled; otherwise it calls `swiotlb_exit()` to remove the unused setup.

## Dependencies
- Depends on memblock DRAM sizing, PowerPC machine support headers, and generic swiotlb helpers.

## Integration points
- Works with platform boot code that may call `swiotlb_detect_4g()`.
- Feeds into the generic swiotlb lifecycle via `swiotlb_print_info()` and `swiotlb_exit()`.

## Risks
- The policy is coarse; it only checks total DRAM span, not per-device DMA limitations.
- Calling `swiotlb_exit()` assumes no later code still expects the buffer to remain active.

## Test/build signals
- Build signal is successful subsystem init registration.
- Runtime signals include swiotlb info output on >4GB systems and clean swiotlb teardown on systems that do not need it.
