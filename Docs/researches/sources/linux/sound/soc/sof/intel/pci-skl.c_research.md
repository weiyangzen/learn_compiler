# Research: sources/linux/sound/soc/sof/intel/pci-skl.c

## Purpose
This file registers the SOF PCI driver for Skylake and Kaby Lake HDaudio devices. It provides descriptors for legacy CAVS platforms using IPC4/AVS firmware and HDA common PCI integration.

## Important APIs and Data Structures
- `skl_desc` maps Skylake machines and `skl_chip_info` to SKL AVS firmware/topology paths.
- `kbl_desc` maps Kaby Lake machines and `skl_chip_info` to KBL AVS firmware/topology paths.
- `sof_pci_ids` maps `HDA_SKL_LP` and `HDA_KBL_LP`.
- The PCI driver uses generic HDA probe and SOF PCI remove/shutdown/PM hooks.

## Control Flow
PCI match selects the SKL or KBL descriptor. `hda_pci_intel_probe()` performs SOF driver-selection gating and runs common SOF PCI probe. The descriptors support IPC4 only, enable DSP-less HDA mode, and use `sof_skl_ops_init()` plus `hda_ops_free`.

## Dependencies
The file depends on SKL chip/ops declarations from HDA headers, HDA generic/common namespaces, SOF PCI glue, Intel SKL/KBL ACPI machine tables, and Linux PCI/module APIs.

## Integration Points
Generic HDA code uses these descriptors for lifecycle, stream initialization, machine selection, and firmware loading. The AVS firmware path and topology path are consumed by SOF loader code for older CAVS platforms.

## Risks
Both SKL and KBL share `skl_chip_info`; descriptors must carry platform differences through machine tables and firmware paths. IPC4-only support differs from later SOF IPC3 defaults and must match available firmware. The descriptors are non-const in this source, unlike most newer PCI descriptors, which can invite accidental mutation.

## Test and Build Signals
Build validation includes SKL ops symbols and PCI ID macros. Runtime validation should cover SKL/KBL PCI probe, AVS firmware loading, nocodec topology selection, DSP-less mode, and suspend/resume.
