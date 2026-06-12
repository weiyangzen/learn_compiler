# Research: sources/linux/sound/soc/sof/intel/pci-ptl.c

## Purpose
This file registers the SOF PCI driver for Panther Lake, Panther Lake-H, and Wildcat Lake HDaudio devices. It defines descriptors for PTL and WCL platforms using IPC4, on-demand boot, and PTL ops.

## Important APIs and Data Structures
- `sof_ptl_ops` is the module-local ops storage initialized by `sof_ptl_ops_init()`.
- `ptl_desc` selects PTL machines, `ptl_chip_info`, and PTL firmware/library paths.
- `wcl_desc` selects WCL firmware/library paths and `wcl_chip_info`, while reusing PTL machine tables.
- `sof_pci_ids` maps `HDA_PTL`, `HDA_PTL_H`, and `HDA_WCL`.

## Control Flow
PCI match selects PTL/PTL-H or WCL descriptor, then `hda_pci_intel_probe()` gates binding and calls common SOF PCI probe. Ops init calls `sof_ptl_set_ops()`. The descriptors support only IPC4, allow DSP-less mode, and enable on-demand DSP boot.

## Dependencies
The file depends on `ptl.h`, PTL ops/chip descriptors, HDA generic/common namespaces, SOF PCI glue, Linux PCI/module APIs, and Intel PTL ACPI machine tables.

## Integration Points
PTL ops and chip info are implemented outside the assigned file set but are the main behavior provider for this PCI glue. `hda.c` provides probe, machine selection, stream setup, IRQ handling, and removal.

## Risks
PTL-H shares `ptl_desc`; any H-specific hardware differences must be covered by `ptl_chip_info` or common tables. WCL reuses PTL machine tables and nocodec topology filename, which should remain intentional. IPC4-only/on-demand boot means firmware path and late boot paths are critical.

## Test and Build Signals
Build validates PTL symbols and PCI ID macros. Runtime validation should cover PTL, PTL-H, and WCL IDs, firmware path selection, on-demand boot, SoundWire matching, DSP-less mode, and PM callbacks.
