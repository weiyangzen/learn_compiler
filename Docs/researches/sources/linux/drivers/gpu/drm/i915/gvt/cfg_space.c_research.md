# Research: sources/linux/drivers/gpu/drm/i915/gvt/cfg_space.c

## Purpose
`cfg_space.c` emulates PCI configuration-space reads and writes for a virtual i915 GPU. It preserves writable-bit semantics, implements BAR sizing and assignment behavior, tracks whether MMIO/aperture regions should be trapped or mapped, and initializes/reset virtual PCI config state.

## Important APIs and Data Structures
Public APIs are `intel_vgpu_emulate_cfg_read()`, `intel_vgpu_emulate_cfg_write()`, `intel_vgpu_init_cfg_space()`, and `intel_vgpu_reset_cfg_space()`. The file defines internal BAR indices for GTT/MMIO, aperture, and PIO, and a byte-granular `pci_cfg_space_rw_bmp` for standard config-space writable bits. It manipulates `vgpu->cfg_space.bar[]`, `pmcsr_off`, virtual config memory from `vgpu_cfg_space()`, and `vgpu->d3_entered`.

## Control Flow
Reads validate size and bounds, then copy from virtual config memory. Writes validate size and bounds, dispatch PCI command writes, ROM BAR writes, BAR writes, SWSCI/opregion writes, or default masked writes. PCI command memory-enable transitions toggle GTTMMIO trapping and aperture mapping. BAR writes support all-ones sizing probes and real assignments. Initialization copies host firmware config space, adjusts class for non-primary vGPUs, hides stolen memory, initializes aperture BAR and BAR sizes, clears command/master bits and unused BARs, and discovers PMCSR offset.

## Dependencies
The file depends on PCI config constants, i915 PCI BAR helpers, opregion emulation, GVT firmware config space, and `intel_vgpu_write_pci_bar()` from outside this file.

## Integration Points
VFIO/KVMGT config-space accesses flow through the read/write emulators. BAR tracking flags are consumed by address-space mapping/trapping logic elsewhere in GVT. Opregion and SWSCI writes integrate with guest ACPI/opregion handling.

## Risks
Incorrect writable-bit masks can expose read-only host-like config bits or break guest PCI probing. BAR all-ones sizing must preserve expected PCI behavior. PMCSR detection assumes a valid capability list in copied config data. Mapping/trapping state must stay synchronized with PCI command memory-enable and BAR changes.

## Test and Build Signals
Runtime signals include warnings on unaligned or out-of-bounds writes and debug logs for power state changes. Guest PCI enumeration, BAR probing, memory enable/disable, and reset behavior are the main integration tests.
