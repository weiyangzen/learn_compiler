# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_debugfs.c

## Purpose
Creates device-level debugfs files for Loongson DRM diagnostics, including chip identification, GEM objects, clocks, benchmark, PCI command enabling, and DRM MM state.

## Important APIs/Data Structures
Key API is `lsdc_debugfs_init()`. Static show callbacks are `lsdc_identify()`, `lsdc_show_mm()`, `lsdc_show_gfxpll_clock()`, `lsdc_show_benchmark()`, and `lsdc_pdev_enable_io_mem()`.

## Control Flow
Debugfs init assigns driver data to each `drm_info_list` entry, creates files at the DRM minor root, then initializes TTM debugfs. Each read callback prints one diagnostic view; `dc_enable` also sets PCI command memory and I/O bits before reporting the result.

## Dependencies
Depends on DRM debugfs/printer APIs, PCI config access, Loongson probe CPU ID helper, benchmark code, GEM debug output, GFX PLL print functions, and TTM debugfs init.

## Integration Points
Registered through `lsdc_drm_driver.debugfs_init` in `lsdc_drv.c`. It exposes state from many driver subsystems in one debug surface.

## Risks
The `dc_enable` debugfs read has side effects on PCI command bits. Benchmark reads can be expensive. Debugfs callbacks assume underlying driver objects remain valid while the DRM minor exists.

## Test/Build Signals
Build signal is successful linkage with all diagnostic providers. Runtime signal is presence of debugfs files `benchmark`, `bos`, `chips`, `clocks`, `dc_enable`, and `mm`.
