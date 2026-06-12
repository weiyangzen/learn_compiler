# Research: sources/linux/drivers/fpga/Kconfig

## Purpose
- Defines the FPGA framework configuration menu, manager drivers, bridge drivers, region support, DFL support, secure update support, and FPGA KUnit test inclusion.
- Encodes build-time dependency and selection rules for the source files in the FPGA subsystem.

## Important APIs/Data Structures
- `menuconfig FPGA` gates the whole framework and enables the FPGA manager class when selected.
- Symbols relevant to this group include `FPGA_MGR_ALTERA_CVP`, `FPGA_MGR_ALTERA_PS_SPI`, `ALTERA_PR_IP_CORE`, `ALTERA_PR_IP_CORE_PLAT`, `SOCFPGA_FPGA_BRIDGE`, `ALTERA_FREEZE_BRIDGE`, `FPGA_DFL`, `FPGA_DFL_FME`, `FPGA_DFL_FME_MGR`, `FPGA_DFL_FME_BRIDGE`, `FPGA_DFL_FME_REGION`, and `FPGA_DFL_AFU`.
- Kconfig `depends on` and `select` clauses express subsystem requirements such as PCI, SPI, OF, HAS_IOMEM, HWMON, PERF_EVENTS, FPGA_BRIDGE, and FPGA_REGION.

## Control Flow
- Configuration starts at `FPGA`; once enabled, individual manager, bridge, region, and DFL choices become visible according to their dependencies.
- Selecting DFL common support also selects the bridge and region frameworks because DFL PR management creates manager, bridge, and region devices.
- No runtime execution lives here; its control flow is the configuration-time path that decides which objects the Makefile may build.

## Dependencies
- Depends on architecture, bus, and subsystem symbols such as `ARCH_INTEL_SOCFPGA`, `PCI`, `SPI`, `OF`, `HAS_IOMEM`, `HWMON`, `PERF_EVENTS`, and `MFD_INTEL_M10_BMC_CORE`.
- Relies on matching Makefile entries to translate enabled symbols into object compilation.

## Integration Points
- Keeps the FPGA manager, bridge, region, DFL, and test trees connected to kernel configuration.
- The DFL FME and AFU driver split in this file mirrors the runtime split between management-engine and accelerator-port feature devices.

## Risks
- Missing dependencies can allow invalid configurations that compile-fail or probe-fail later.
- Overly strict dependencies can hide useful COMPILE_TEST coverage or prevent valid modular builds.
- Symbol/object drift with the Makefile would silently drop drivers from enabled configurations.

## Test/Build Signals
- `allmodconfig`, `allyesconfig`, and targeted builds of each FPGA/DFL symbol are the primary signals.
- Menu visibility for dependent symbols, especially DFL FME subdrivers and Altera PR/CvP/SPI managers, confirms the configuration graph is intact.
