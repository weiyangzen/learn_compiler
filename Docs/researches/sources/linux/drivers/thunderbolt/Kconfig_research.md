# Research: sources/linux/drivers/thunderbolt/Kconfig

## Purpose
This Kconfig file defines the Thunderbolt/USB4 driver configuration, debugfs controls, KUnit tests, and a DMA traffic test module.

## Important APIs/Data Structures
Symbols are `USB4`, `USB4_DEBUGFS_WRITE`, `USB4_DEBUGFS_MARGINING`, `USB4_KUNIT_TEST`, and `USB4_DMA_TEST`. `USB4` is a tristate menuconfig that depends on PCI, selects CRC32, NVMEM, and USB_COMMON, and implies IOMMU DMA protection on x86_64.

## Control Flow
Enabling `USB4` builds the main Thunderbolt/USB4 driver. Debugfs write and margining options depend on debugfs. KUnit and DMA test options add test-specific code when enabled.

## Dependencies
Dependencies include PCI, NVMEM, USB common infrastructure, DEBUG_FS for debug controls, and KUNIT for tests.

## Integration Points
The symbols feed the Thunderbolt Makefile and control compilation of optional debug/test objects.

## Risks
Debugfs write support intentionally allows low-level hardware manipulation and is marked dangerous. Margining exposes hardware testing interfaces and should remain debugfs-gated. Test modules must not be enabled accidentally in production configs.

## Test/Build Signals
Build signals include main module/object compilation under `CONFIG_USB4`, KUnit test builds under `CONFIG_USB4_KUNIT_TEST`, and `thunderbolt_dma_test.o` when `CONFIG_USB4_DMA_TEST` is enabled.
