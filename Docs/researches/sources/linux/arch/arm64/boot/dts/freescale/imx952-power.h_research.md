# Research: sources/linux/arch/arm64/boot/dts/freescale/imx952-power.h

## Purpose
This header defines i.MX952 power-domain and performance-domain IDs for device-tree and related binding consumers. It serves as the symbolic mapping between Linux-visible names and fixed integer identifiers for major SoC partitions.

## Important APIs/data structures
The interface is 34 preprocessor constants split into two groups:

- `IMX952_PD_*`: 21 power-domain IDs from `IMX952_PD_ANA` through `IMX952_PD_WAKEUP`.
- `IMX952_PERF_*`: 12 performance-domain IDs from `IMX952_PERF_M33` through `IMX952_PERF_DISP`.

Notable structure:

- There are per-core `A55C0`..`A55C3` IDs plus `A55P`, but fewer A55 cores than the i.MX95 variant.
- Performance domains track accelerator/display/camera blocks but do not include `ELE`, unlike i.MX95.

## Control flow
There is no executable control flow. The preprocessor maps symbolic names to integers, guarded by `__IMX952_POWER_H__`.

## Dependencies
- Self-contained header with no includes.
- External dependency on power-domain providers, firmware, and DTS bindings that must all agree on the numbering.

## Integration points
- DTS nodes that declare membership in i.MX952 power domains.
- Performance-scaling or firmware interfaces keyed by the `IMX952_PERF_*` IDs.
- Board and SoC descriptions for GPU, HSIO, M7, NETC, NPU, VPU, display, camera, and wakeup blocks.

## Risks
- Renumbering would be an ABI break with no local safety net.
- Minimal comments mean the semantic scope of some domains must be inferred externally.
- Similarity to adjacent i.MX94/i.MX95 headers creates a maintenance risk if changes are ported mechanically between families.

## Test/build signals
- Compile-time validation is limited to syntax and successful inclusion.
- Runtime validation depends on correct power and performance management behavior on i.MX952 hardware.
- The file has no assertions, generated metadata, or version tags.
