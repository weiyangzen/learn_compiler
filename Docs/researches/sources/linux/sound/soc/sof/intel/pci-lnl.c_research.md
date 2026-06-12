# Research: sources/linux/sound/soc/sof/intel/pci-lnl.c

## Purpose
This file registers the SOF PCI driver for Lunar Lake HDaudio devices. It defines the LNL descriptor, a local ops-init wrapper, and the PCI ID table.

## Important APIs and Data Structures
- `sof_lnl_ops` is the module-local ops storage populated by `sof_lnl_ops_init()`.
- `sof_lnl_ops_init()` calls `sof_lnl_set_ops()`.
- `lnl_desc` selects LNL machine/SoundWire tables, `lnl_chip_info`, IPC4-only operation, DSP-less mode, on-demand DSP boot, and IPC4 firmware/library/topology paths.
- `sof_pci_ids` maps `HDA_LNL_P` to `lnl_desc`.

## Control Flow
On PCI match, generic HDA PCI probe runs and later calls the descriptor's ops init. The LNL ops setup inherits MTL behavior and overrides selected lifecycle callbacks. On-demand DSP boot means firmware may be started only when needed rather than during initial probe.

## Dependencies
The file depends on `lnl.h`, HDA generic/common namespaces, SOF PCI glue, Intel LNL ACPI machine tables, and Linux PCI/module APIs.

## Integration Points
`lnl.c` provides the ops initializer and chip descriptor. `hda.c` consumes the descriptor for SoundWire, HDA stream setup, machine selection, and probe/remove. Firmware loaders use `intel/sof-ipc4/lnl` and related IPC4 paths.

## Risks
The descriptor is IPC4-only; firmware packaging or topology mismatches are fatal. On-demand DSP boot shifts boot errors later into stream or BPT paths. LNL SoundWire alternate tables must match ACPI-reported devices for correct machine selection.

## Test and Build Signals
Build validates `sof_lnl_set_ops()` and `lnl_chip_info` visibility. Runtime validation includes LNL-P PCI probe, on-demand boot, DSP-less mode, SoundWire machine matching, and IPC4 firmware/topology loading.
