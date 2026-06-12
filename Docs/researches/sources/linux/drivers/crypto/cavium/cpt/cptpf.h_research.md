# Research: sources/linux/drivers/crypto/cavium/cpt/cptpf.h

## Purpose
- Declares the PF-side driver constants and the persistent PF data structures used by the CPT physical-function implementation.

## Important APIs/Data Structures
- Defines hardware and driver limits such as `CPT_MAX_CORE_GROUPS`, `CPT_MAX_SE_CORES`, `CPT_MAX_AE_CORES`, `CPT_MAX_VF_NUM`, and PF MSI-X vector layout.
- `struct microcode` tracks one loaded firmware image, its DMA buffer, core mask, group assignment, and version string.
- `struct cpt_vf_info` stores per-VF state, priority, VF ID, and queue length.
- `struct cpt_device` is the PF runtime anchor containing flags, BAR base, PCI device pointer, microcode slots, and discovered core counts.
- Exports `cpt_mbox_intr_handler()` for use by PF interrupt code.

## Control Flow
- Header-only file: it does not execute logic, but its structs define the mutable state updated during PF probe, firmware load, mailbox handling, and SR-IOV enablement.

## Dependencies
- Includes `cpt_common.h` for shared register definitions and types.

## Integration Points
- `cptpf_main.c` owns `struct cpt_device` lifecycle.
- `cptpf_mbox.c` updates `vfinfo[]` and uses the microcode/group fields when binding queues to engine groups.

## Risks
- Core and VF maxima are compile-time constants; any hardware variant outside these bounds would require source changes.
- The PF and mailbox logic assume the `microcode` and `vfinfo` arrays are the single source of truth for loaded groups and VF state.

## Test/Build Signals
- Build signal: PF sources and the exported mailbox handler depend on these declarations matching implementation.
- Runtime signal: correct SR-IOV and firmware behavior depends on the state layout remaining synchronized with PF code.
