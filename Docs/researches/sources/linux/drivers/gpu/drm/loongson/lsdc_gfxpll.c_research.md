# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_gfxpll.c

## Purpose
Implements GFX PLL support for the shared Loongson clock feeding the display controller, graphics memory controller, and GPU. It maps the PLL register, reads current divisors, computes reported rates, prints diagnostics, and registers managed cleanup.

## Important APIs/Data Structures
Key API is `loongson_gfxpll_create()`. Important internal types are `struct loongson_gfxpll_bitmap` and `union loongson_gfxpll_reg_bitmap`, which model the 64-bit PLL register layout. Operation table `lsdc_gmc_gpu_funcs` provides init, update, get_rates, and print callbacks.

## Control Flow
Creation allocates a PLL object, fills register base and size from the chip descriptor, assigns funcs, initializes by ioremapping the register and printing rates, returns the object, and registers cleanup. Rate reading loads the 64-bit register, stores divisors into `parms`, computes pre-output frequency, and divides into DC/GMC/GPU MHz rates.

## Dependencies
Depends on delay and DRM managed/printer APIs, central Loongson descriptor state, and MMIO readq/readl depending on word size.

## Integration Points
Called from `lsdc_create_device()` before VRAM and KMS init. Debugfs prints GFX PLL state through this object's funcs.

## Risks
`loongson_gfxpll_update()` is a TODO that returns success without changing hardware. Division by zero would occur if hardware reports zero divisors. Bitfield layout assumes little-endian Loongson register packing.

## Test/Build Signals
Build signal is successful GFX PLL creation linkage. Runtime signals include debugfs `clocks` output and probe-time rate logging.
