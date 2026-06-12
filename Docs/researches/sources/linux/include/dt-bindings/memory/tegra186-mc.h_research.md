# Research: sources/linux/include/dt-bindings/memory/tegra186-mc.h

## Purpose
This header is the NVIDIA Tegra186 memory-controller/SMMU binding ID map. It gives device trees symbolic names for memory clients, stream IDs, software groups, or memory-controller reset selectors used by Tegra memory and IOMMU bindings.

## Important APIs/Data Structures
The file exports 146 constants/macros, centered on 74 SMMU stream IDs and 72 memory client IDs. Representative definitions are `TEGRA186_SID_INVALID`, `TEGRA186_SID_PASSTHROUGH`, `TEGRA186_SID_HOST1X`, `TEGRA186_SID_CSI`, `TEGRA186_SID_VIC`, `TEGRA186_SID_VI`, `TEGRA186_SID_ISP`, `TEGRA186_SID_NVDEC`, `TEGRA186_MEMORY_CLIENT_APEDMAW`, `TEGRA186_MEMORY_CLIENT_NVDISPLAYR1`, `TEGRA186_MEMORY_CLIENT_VICSRD1`, `TEGRA186_MEMORY_CLIENT_NVDECSRD1`, among 146 exported constants/macros. The names distinguish display, host1x, GPU, video, audio, storage, USB, PCIe, firmware, and DMA clients where that SoC exposes them.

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
