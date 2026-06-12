# Research: sources/linux/drivers/memory/tegra/tegra114.c

## Purpose
This file supplies Tegra114-specific memory-controller data to the common Tegra MC driver. It is primarily static description data: MC clients, latency allowance defaults, SMMU register bits, memory arbitration register lists, interrupt masks, reset IDs, and the `tegra114_mc_soc` descriptor.

## Important APIs and Data Structures
`tegra114_mc_clients[]` is the largest data structure. Each `struct tegra_mc_client` entry assigns a client ID, human-readable name, SWGROUP, optional SMMU enable register/bit, and latency allowance register field/default. Clients cover display, graphics, video, host, audio, SATA, AFI, XUSB, SD/MMC, ISP, VI, and other Tegra114 masters.

The file also defines Tegra114 memory-controller register descriptors and reset descriptors. `tegra114_mc_resets[]` maps reset IDs from DT bindings to client names, control/status registers, and bits. The exported `tegra114_mc_soc` ties all arrays together with client count, interrupt masks, reset ops, ops, register count, and address bit width.

## Control Flow
There is no active algorithm beyond static initialization. At runtime, `mc.c` selects `tegra114_mc_soc` from its OF match table. The common driver then iterates the client table to program latency allowance defaults, decodes interrupts using client IDs/names, loads EMEM timing data against the provided register list, and exposes reset IDs described here.

## Dependencies
The file depends on DT binding IDs from `<dt-bindings/memory/tegra114-mc.h>`, local `mc.h`, and common public Tegra MC data structures. It is compiled into the common `tegra-mc` object when `CONFIG_ARCH_TEGRA_114_SOC` is enabled.

## Integration Points
The SoC descriptor is consumed by the common MC OF match for `nvidia,tegra114-mc`. Reset IDs integrate with reset-controller consumers. SWGROUP and SMMU fields integrate with Tegra memory isolation/IOMMU setup through common MC logic. Latency allowance defaults affect memory arbitration for all listed clients.

## Risks
The correctness of this file depends on table accuracy. A wrong client ID, SMMU bit, latency register, reset bit, or EMEM register list causes common code to program or report the wrong hardware field. Because it is static data, most failures appear only under runtime hardware access or interrupt/reset testing.

## Test and Build Signals
Build validation requires `CONFIG_ARCH_TEGRA_114_SOC` to compile this data with `mc.c`. Runtime signals include successful bind to `nvidia,tegra114-mc`, latency allowance programming for all clients, meaningful MC fault logs naming Tegra114 clients, reset-controller operations for described clients, and EMEM timing writes using the Tegra114 register list.
