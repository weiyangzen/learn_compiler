# Research: sources/linux/sound/soc/sof/intel/nvl.c

## Purpose
This file defines Nova Lake SOF HDA support by reusing Panther Lake operations and declaring Nova Lake and Nova Lake-S chip descriptors.

## Important APIs and Data Structures
- `sof_nvl_set_ops()` delegates ops setup to `sof_ptl_set_ops()`.
- `nvl_chip_info` describes the 4-core Nova Lake ACE4.0 variant.
- `nvl_s_chip_info` describes the 2-core Nova Lake-S ACE4.0 variant.
- Both descriptors use MTL IPC registers, LNL ROM status, LNL SoundWire IRQ/wake helpers, MTL code-loader/power-down, and LNL interrupt disable.

## Control Flow
Ops initialization is intentionally a pass-through to PTL ops. Runtime behavior is therefore defined by PTL/MTL/LNL helpers selected through the descriptor callbacks. PCI binding chooses between `nvl_chip_info` and `nvl_s_chip_info`, then generic HDA probe consumes the descriptor.

## Dependencies
The file depends on HDA common declarations, MTL register/helper definitions, LNL SoundWire helpers, PTL ops, and NVL header declarations. It imports MTL, LNL, and PTL namespaces.

## Integration Points
`pci-nvl.c` uses the exported `sof_nvl_set_ops()` and chip descriptors. Generic HDA code uses the descriptors for firmware boot, IPC, power-down, SoundWire, and platform naming.

## Risks
Because NVL reuses PTL ops, behavior changes in PTL can affect NVL without local code changes. Descriptor fields must stay aligned with real hardware capabilities, especially core counts, ACE version, and firmware/topology platform strings. Both descriptors use platform name `"nvl"`, while PCI descriptors distinguish firmware paths for NVL and NVL-S.

## Test and Build Signals
Build signals include namespace imports for MTL/LNL/PTL and descriptor visibility. Runtime validation should cover both NVL and NVL-S PCI IDs, on-demand DSP boot, ACE4.0 topology paths, SoundWire IRQ/wake handling, and firmware boot with the selected core count.
