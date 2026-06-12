# Research: sources/linux/drivers/pci/controller/mobiveil/pcie-layerscape-gen4.c

## Purpose
This file provides the NXP Layerscape Gen4 PCIe platform wrapper around the shared Mobiveil host driver. It supplies Layerscape-specific link detection, interrupt setup, reset recovery, and platform probe glue.

## Important APIs and Data Structures
`struct ls_g4_pcie` embeds `struct mobiveil_pcie`, a delayed work item, and an IRQ number. `ls_g4_pcie_pab_ops` overrides Mobiveil link-up detection using PF debug LTSSM state. `ls_g4_pcie_rp_ops` overrides interrupt initialization. Helpers access PF registers at `PCIE_PF_OFF`.

## Control Flow
Probe requires an `msi-parent`, allocates a host bridge with private Layerscape state, initializes Mobiveil ops, stores driver data, initializes delayed reset work, and calls `mobiveil_pcie_host_probe()`. After shared host probing, it enables Layerscape interrupts. The ISR checks Mobiveil interrupt status, disables interrupts and schedules delayed reset work on PAB reset, then clears status. Reset work clears bus reset in bridge control, waits for PAB reset/activity conditions, toggles PF debug write-enable and reset bits, calls `mobiveil_host_init()` in reinit mode, waits for link L0, and re-enables interrupts if recovery fails.

## Dependencies
The file depends on the Mobiveil shared header and host layer, platform IRQs, OF PCI helpers, delayed work, and Layerscape-specific PF/LUT register layout. It requires MSI infrastructure through the Kconfig path.

## Integration Points
It binds to `fsl,lx2160a-pcie`. The shared Mobiveil host probe handles bridge scanning, config windows, MSI, and INTx domains, while this wrapper supplies custom link-up and interrupt handling. The delayed work path reinvokes shared host initialization after a reset event.

## Risks
The reset recovery flow is timing-sensitive and relies on polling PAB reset and activity within fixed loops. Interrupts are disabled before reset work and only re-enabled on recovery failure in the current control path, so behavior after successful recovery depends on hardware and shared state. Probe rejects DT without `msi-parent`.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_PCIE_LAYERSCAPE_GEN4` and Mobiveil host symbols. Runtime signals include link-up from PF debug state `0x2d`, successful shared host probe, interrupt registration by name `intr`, reset interrupt handling, and successful `mobiveil_host_init(..., true)` after PAB reset.
