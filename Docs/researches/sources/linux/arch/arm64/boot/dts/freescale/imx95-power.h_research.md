# Research: sources/linux/arch/arm64/boot/dts/freescale/imx95-power.h

## Purpose
This header defines numeric IDs for i.MX95 power domains and performance domains. It is the DTS-facing symbolic map for partitioning SoC resources such as camera, display, GPU, HSIO, NETC, NOC, NPU, VPU, wakeup, and individual A55 cores.

## Important APIs/data structures
The file exposes 37 constants in two families:

- `IMX95_PD_*` declares 23 power-domain identifiers from `IMX95_PD_ANA` to `IMX95_PD_WAKEUP`.
- `IMX95_PERF_*` declares 14 performance-domain identifiers from `IMX95_PERF_ELE` to `IMX95_PERF_DISP`.

Notable structure:

- i.MX95 has per-core A55 domain IDs for cores `0` through `5`, plus a cluster/peripheral-like `A55P` domain.
- Performance domains cover more accelerator blocks than i.MX94, adding explicit `GPU`, `VPU`, and `CAM`.

## Control flow
There is no runtime logic. The file participates only in preprocessing:

- `__IMX95_POWER_H__` guards against repeat inclusion.
- DTS/C consumers resolve symbolic domain names to integer literals.

The numeric ordering itself is the only behavioral contract.

## Dependencies
- No included headers.
- External dependency on power-domain providers and firmware interfaces that must honor the same numbering.
- External dependency on DTS bindings that use these IDs when describing domain membership or performance controls.

## Integration points
- i.MX95 DTS/DTSI nodes for devices associated with power and performance domains.
- Power-domain framework glue or SCMI/back-end firmware that maps Linux domain IDs to platform management operations.
- Board bring-up flows where enabling camera, GPU, NPU, or VPU blocks requires the correct domain reference.

## Risks
- Silent ABI break risk if IDs are renumbered.
- The file relies on name clarity instead of comments, so ambiguous blocks such as `CCMSRCGPC` or `ELE` must be understood from external context.
- Per-core A55 identifiers increase the chance of off-by-one mistakes in consumers.

## Test/build signals
- Preprocessor and DT build provide syntax-level validation only.
- Runtime validation is platform specific: devices in these domains must power up, suspend, and scale correctly.
- No built-in assertions or generated checksum markers exist in the file.
