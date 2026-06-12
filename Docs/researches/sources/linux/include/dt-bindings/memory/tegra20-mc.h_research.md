# Research: sources/linux/include/dt-bindings/memory/tegra20-mc.h

## Purpose
This header is the NVIDIA Tegra20 memory-controller/SMMU binding ID map. It gives device trees symbolic names for memory clients, stream IDs, software groups, or memory-controller reset selectors used by Tegra memory and IOMMU bindings.

## Important APIs/Data Structures
The file exports 67 constants/macros, centered on 15 memory-controller reset IDs and 67 memory client IDs. Representative definitions are `TEGRA20_MC_RESET_AVPC`, `TEGRA20_MC_RESET_DC`, `TEGRA20_MC_RESET_DCB`, `TEGRA20_MC_RESET_EPP`, `TEGRA20_MC_RESET_2D`, `TEGRA20_MC_RESET_HC`, `TEGRA20_MC_RESET_ISP`, `TEGRA20_MC_RESET_MPCORE`, `TEGRA20_MC_PPCSAHBSLVW`, `TEGRA20_MC_VDEBSEVW`, `TEGRA20_MC_VDEMBEW`, `TEGRA20_MC_VDETPMW`, among 67 exported constants/macros. The names distinguish display, host1x, GPU, video, audio, storage, USB, PCIe, firmware, and DMA clients where that SoC exposes them.

## Control Flow
There is no executable control flow. Device-tree source includes this header, dtc expands these constants in `iommus`, memory-client, or reset specifier cells, and Tegra memory-controller/IOMMU/reset drivers parse the numeric cells during boot.

## Dependencies
This header has no include dependencies and relies on SoC-specific numeric assignments matching the Tegra memory-controller driver data and hardware manuals. Later Tegra generations also depend semantically on SMMU stream-ID programming.

## Integration Points
The constants integrate board and SoC DTS files with Tegra MC, SMMU, host1x/display, GPU, camera, media, storage, USB, PCIe, BPMP/firmware, and reset-control paths. They are part of the stable DT ABI between hardware descriptions and Tegra kernel drivers.

## Risks
Memory client IDs and SIDs are hardware-visible routing values. Reusing a constant from another Tegra generation, changing a numeric assignment, or confusing read/write client IDs can break IOMMU isolation, memory fault attribution, or reset sequencing.

## Test/Build Signals
Use dtc and `make dtbs_check` on Tegra DTS files that include this header. Runtime signals are successful MC/SMMU probe, expected IOMMU group attachment for devices, correct stream-ID programming, and memory-controller fault reports naming the expected client when fault injection or invalid DMA is tested.
