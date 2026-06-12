# Research: sources/linux/sound/soc/sof/intel/pci-icl.c

## Purpose
This file registers the SOF PCI driver for Ice Lake and Jasper Lake HDaudio devices. It maps PCI IDs to ICL or JSL descriptors, selecting the appropriate chip info, ops, machine tables, and firmware/topology names.

## Important APIs and Data Structures
- `icl_desc` uses ICL machine and SoundWire alternate tables, `icl_chip_info`, `sof_icl_ops`, and `sof_icl_ops_init`.
- `jsl_desc` uses JSL machines, `jsl_chip_info`, and CNL ops/init.
- `sof_pci_ids` maps `HDA_ICL_LP`, `HDA_ICL_H`, `HDA_ICL_N`, and `HDA_JSL_N`.
- The PCI driver delegates lifecycle to generic HDA/SOF PCI functions.

## Control Flow
PCI ID matching chooses ICL or JSL behavior. ICL uses the ICL ops setup from `icl.c`; JSL reuses CNL-style ops while using JSL chip info and file paths. Both descriptors support IPC3 and IPC4 with IPC3 default and DSP-less HDA mode.

## Dependencies
The module depends on ICL and CNL platform symbols, HDA generic/common namespaces, SOF PCI glue, Linux PCI/module APIs, and Intel ACPI machine tables.

## Integration Points
`hda.c` consumes the selected descriptor for machine selection, SoundWire scan/probe, firmware loading, and HDA stream setup. `icl.c` supplies ICL-specific ops and `icl_chip_info`; other platform files supply JSL/CNL support referenced by the descriptor.

## Risks
JSL and ICL share the same PCI driver but not all chip/ops behavior, so PCI ID mapping must remain exact. Incorrect firmware filenames or default IPC selection can prevent boot. Missing SoundWire alternate machines would affect ICL SoundWire designs.

## Test and Build Signals
Build coverage includes ICL and CNL namespace imports. Runtime validation includes ICL LP/H, ICL-N, and JSL-N PCI matching, IPC3 and IPC4 firmware paths, SoundWire machine selection on ICL, and DSP-less mode behavior.
