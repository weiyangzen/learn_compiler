# Research: sources/linux/arch/powerpc/platforms/powernv/eeh-powernv.c

## Purpose
This file is the PowerNV backend for EEH (Enhanced Error Handling). It binds generic EEH recovery logic to OPAL PHB/PE services, handles OPAL PCI error interrupts, discovers and tracks EEH processing elements, retrieves diagnostics, and performs PE/PHB reset and recovery operations.

## Important APIs/Data Structures
- `static struct eeh_ops pnv_eeh_ops`: the platform vtable registered with generic EEH code.
- Initialization path: `eeh_powernv_init()` and `pnv_eeh_post_init()`.
- Device discovery and config access: `pnv_eeh_probe()`, `pnv_eeh_read_config()`, and `pnv_eeh_write_config()`.
- State and recovery paths: `pnv_eeh_get_state()`, `pnv_eeh_reset()`, `pnv_eeh_set_option()`, and `pnv_eeh_restore_config()`.
- Error intake path: `pnv_eeh_event()` plus `pnv_eeh_next_error()`.
- Reset helpers for PHBs, root buses, bridges, and FLR/AF-FLR: `pnv_eeh_phb_reset()`, `pnv_eeh_root_reset()`, `pnv_eeh_bridge_reset()`, `pnv_eeh_do_flr()`, `pnv_eeh_do_af_flr()`.
- Diagnostic helpers for PHB and P7IOC hub data.

## Control Flow
- `eeh_powernv_init()` checks for OPAL firmware, sets probe mode and log-handling flags, sizes PE auxiliary buffers based on PHB diagnostic size, installs a PCI device-add callback, and calls `eeh_init(&pnv_eeh_ops)`.
- `pnv_eeh_post_init()` requests an OPAL PCI error event IRQ, registers the interrupt handler, enables or masks it depending on global EEH state, toggles PHB flags, and creates debugfs injection/register files when available.
- `pnv_eeh_probe()` is called per PCI device:
  - Builds capability metadata (`pcix_cap`, `pcie_cap`, `af_cap`, `aer_cap`).
  - Computes the device's PE number from the PHB IODA map.
  - Locates an upstream PE and inserts the device into the EEH PE tree.
  - Applies special config-restriction behavior for certain Broadcom NICs.
  - Caches the primary bus and enables global EEH plus the event IRQ on first use.
  - Saves BARs for later recovery.
- Runtime error handling:
  - `pnv_eeh_event()` masks the IRQ and sends a generic failure event to the EEH core.
  - `pnv_eeh_next_error()` drains pending EEH events, iterates PHBs, asks OPAL for the highest-priority next error, classifies it as dead IOC/PHB, fenced PHB, informative event, or frozen PE, gathers diagnostics early, and returns the next actionable EEH code.
- State queries:
  - `pnv_eeh_get_state()` dispatches to PHB or PE state queries, converts OPAL freeze state to EEH state bits, marks PEs isolated on first freeze, and requests early diagnostic dumps.
- Recovery:
  - `pnv_eeh_set_option()` thaws MMIO or DMA freeze, or requests a PE freeze.
  - `pnv_eeh_reset()` selects among PHB reset, root reset, bridge reset, or VF FLR/AF-FLR, with special P7IOC cleanup of stale error-injection registers.
  - `pnv_eeh_restore_config()` issues `opal_pci_reinit()` after reset for non-VF devices.

## Dependencies
- Generic EEH core types and helpers from `<asm/eeh.h>` and `<asm/eeh_event.h>`.
- OPAL PCI error, reset, poll, diagnostic, and error-injection calls.
- PowerNV PHB/IODA structures and PCI config access helpers from local `powernv.h` and `pci.h`.
- Linux PCI core, IRQ, debugfs, procfs, and device-tree support.

## Integration Points
- Registers the PowerNV-specific `eeh_ops` with the architecture EEH framework.
- Consumes OPAL event interrupts and OPAL PCI service calls.
- Hooks `ppc_md.pcibios_bus_add_device` to probe devices as they appear.
- Exposes debugfs error injection and low-level PHB register access when debugfs is enabled.
- Coordinates closely with PHB model-specific callbacks such as `freeze_pe`, `unfreeze_pe`, and `get_pe_state`.

## Risks
- Recovery behavior depends heavily on correct OPAL semantics; subtle firmware differences can affect reset scope, freeze clearing, and diagnostic availability.
- Config-space blocking for restricted adapters and during reset is deliberately invasive and can surprise generic PCI flows if state flags drift.
- Early diagnostic dumping is necessary to preserve evidence, but it also couples error handling to PHB-specific log formats and buffer sizing.
- The code handles compound/master/slave PEs and multiple PHB models, increasing the chance of model-specific edge cases.

## Test/Build Signals
- Built only when `CONFIG_EEH` selects `eeh-powernv.o` from the PowerNV Makefile.
- Initialization runs via `machine_arch_initcall(powernv, eeh_powernv_init)`.
- Runtime signals include successful OPAL event IRQ registration, debugfs entry creation, and observable EEH recovery/logging on injected or real PCI faults.
