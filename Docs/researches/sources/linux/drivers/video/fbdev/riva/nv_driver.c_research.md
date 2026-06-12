# Research: sources/linux/drivers/video/fbdev/riva/nv_driver.c

## Purpose
`nv_driver.c` contains RIVA/NVIDIA setup helpers used by the main framebuffer driver after MMIO has been mapped. It detects display routing, flat-panel and CRTC selection, framebuffer memory size, maximum dot clock, common MMIO sub-block addresses, and then asks the low-level hardware layer to populate `RIVA_HW_INST`.

## Important APIs/Data Structures
The exported local-driver functions are `riva_common_setup()`, `riva_get_memlen()`, and `riva_get_maxdclk()`, declared in `rivafb.h`. Internal helpers include `riva_is_connected()` for analog-output probing through PRAMDAC registers, `riva_override_CRTC()` for module-parameter override, and `riva_is_second()` for selecting primary versus secondary CRTC. The key data object is `struct riva_par`, especially `Chipset`, `FlatPanel`, `SecondCRTC`, `forceCRTC`, `pdev`, `ctrl_base`, and the embedded `RIVA_HW_INST`.

## Control Flow
`rivafb_probe()` calls `riva_common_setup()` after mapping control registers and PRAMIN. This function assigns MMIO block pointers for PRAMDAC, PFB, PFIFO, PGRAPH, PEXTDEV, PTIMER, PMC, FIFO, and VGA I/O windows, then detects VGA I/O base from the MISC register. It auto-enables flat-panel mode for known laptop chip IDs, chooses second CRTC for selected mobile/two-head chips through fixed tables and connection probes, finalizes per-head PCIO/PCRTC/PRAMDAC/PDIO pointers, and calls `RivaGetConfig()`. `riva_get_memlen()` and `riva_get_maxdclk()` are later used by probe to size the framebuffer mapping and cap mode clocks.

## Dependencies
This file depends on PCI config access, PCI device IDs, memory-mapped register helpers from `riva_hw.h`, chipset constants from `nv_type.h`, and local private state from `rivafb.h`. Integrated nForce memory sizing reads host-bridge PCI config registers on bus/device slots 0:1 and uses the same PCI domain as the display device. Register accesses assume `ctrl_base`, `PCRTC0`, and `PRAMIN` have already been initialized by the caller.

## Integration Points
The main integration point is `rivafb_probe()` in `fbdev.c`, which relies on this file to normalize display routing before EDID and mode setup. `riva_common_setup()` bridges OS-specific PCI/MMIO resource mapping to the OS-agnostic `RivaGetConfig()` hardware interface in `riva_hw.c`. The CRTC choice affects all later VGA indexed-register accesses because it changes `par->riva.PCIO`, `PCRTC`, `PRAMDAC`, and `PDIO`.

## Risks
Display routing uses hard-coded chipset lists and analog presence checks that may fail on uncommon boards, which is why `forceCRTC` exists. Integrated GPU memory sizing assumes companion PCI devices exist and does not guard every `pci_get_domain_bus_and_slot()` result before config reads. The memory and dot-clock routines duplicate some logic from `riva_hw.c`; divergence can create inconsistent state between `info->fix.smem_len`, `dclk_max`, and `RIVA_HW_INST`.

## Test/Build Signals
Build signal is successful `rivafb` compilation with `nv_driver.c` linked into the driver. Runtime signals include probe logs for laptop flat-panel assumptions, detected or forced CRTC controller, correct framebuffer size on NV3/NV4/NV10-family devices, and mode validation respecting the returned max dot clock. Dual-head and integrated nForce hardware are the most important paths to exercise.
