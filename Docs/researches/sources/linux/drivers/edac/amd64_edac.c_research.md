# Research: sources/linux/drivers/edac/amd64_edac.c

## Purpose

This file implements AMD64 memory-controller EDAC support across a very wide hardware range: legacy K8/F10/F15/F16 DCT-based systems, Zen/Hygon UMC-based systems, and newer GPU/APU HBM variants. It discovers per-node topology, exposes EDAC memory-controller instances, controls scrub rate on older parts, optionally supports debug error injection, and decodes hardware MCE/MCA events into EDAC reports.

## Important APIs/Data Structures

- Global state:
- `pci_ctl` and `pci_ctl_dev` for generic EDAC PCI reporting on older systems.
- `ecc_stngs` for per-node ECC-reporting state.
- `msrs` for per-CPU MSR access.
- Main private data comes from `struct amd64_pvt` in the header.
- Polymorphic behavior is selected through `struct low_ops` with three major implementations:
- `dct_ops` for older DCT/NB-based controllers,
- `umc_ops` for Zen-era CPUs,
- `gpu_ops` for HBM-capable GPU/APU nodes.
- Key functional areas:
- PCI config access wrappers and DCT-selection helpers,
- scrub-rate get/set logic,
- system-address to csrow/channel decoding,
- syndrome decode helpers,
- MCE decode paths: `decode_bus_error()` and `decode_umc_error()`,
- hardware discovery/setup: `per_family_init()`, `*_hw_info_get()`, `*_setup_mci_misc_attrs()`,
- probe/teardown orchestration: `probe_one_instance()`, `remove_one_instance()`, module init/exit.

## Control Flow

- Module init:
- refuses to load if GHES already owns error reporting or another EDAC owner is present,
- verifies the CPU family against the AMD/Hygon match table and requires AMD northbridge enumeration,
- initializes EDAC opstate, allocates per-node settings and per-CPU MSR helpers,
- probes every AMD NB node with `probe_one_instance()`.
- Per-node probe:
- allocates `ecc_settings` and `amd64_pvt`,
- `per_family_init()` selects family/model IDs, controller name, maximum controller count, and the proper ops table,
- `ops->hw_info_get()` reads hardware topology/register state,
- skips nodes without memory,
- verifies ECC enablement and optionally forces older hardware reporting if `ecc_enable_override` is set,
- `init_one_instance()` allocates `mem_ctl_info`, sets EDAC attributes, initializes csrows/dimms, and registers with EDAC core.
- Runtime error decode:
- pre-Zen systems register `decode_bus_error()`, which maps a northbridge MCE to a node, extracts syndrome/address, translates system address to csrow/channel, and logs through EDAC.
- Zen-era systems register `decode_umc_error()`, which derives channel/csrow from MCA metadata, converts normalized UMC addresses to system addresses with AMD ATL helpers, and logs the result.
- Family-specific setup:
- DCT path collects sibling PCI functions, range registers, DBAM state, NB config, memory type, scrub interfaces, and csrow layout.
- UMC path reads SMN base/mask/config/ecc registers and fills per-UMC topology.
- GPU path adapts UMC logic for HBM channel numbering and node maps.
- Module exit unregisters decoders, tears down EDAC instances, frees PCI control, settings, and MSR helpers.

## Dependencies

- Compile-time: x86 AMD/Hygon support, AMD northbridge helpers, node helpers, MCE/MCA infrastructure, RAS, EDAC core.
- Kconfig-level coupling:
- requires `EDAC_DECODE_MCE`,
- depends on `AMD_NB` and `AMD_NODE`,
- debug/injection features are only reachable with `CONFIG_EDAC_DEBUG`.
- Runtime dependencies:
- accurate AMD NB enumeration,
- accessible sibling PCI functions or SMN space depending on family,
- no firmware-first GHES ownership conflict.

## Integration Points

- Integrates with EDAC core as one memory-controller instance per AMD NB node.
- Integrates with AMD MCE decoding via `amd_register_ecc_decoder()` / `amd_unregister_ecc_decoder()`.
- Integrates with EDAC PCI generic reporting for older systems through `edac_pci_create_generic_ctl()`.
- Exposes scrub-rate controls for older DCT-based controllers and debug/injection sysfs attributes when built with EDAC debug support.
- Uses AMD ATL address conversion on newer UMC systems to map MCA addresses back into system physical address space.

## Risks

- This is a high-risk maintenance file because it spans many incompatible hardware generations in one code path.
- Address decode can fail at several stages: node mapping, syndrome interpretation, csrow translation, or normalized-address conversion. The driver handles these as degraded EDAC reports, but correctness is sensitive to bitfield definitions.
- `ecc_enable_override` can change hardware reporting state on older systems; the code explicitly warns that forcing ECC on newer systems is not recommended.
- GHES ownership and EDAC ownership checks are necessary because duplicate consumers of the same hardware error state would race.
- GPU/APU HBM support reuses the same framework with different channel numbering semantics, which raises abstraction complexity further.

## Test/Build Signals

- Built when `CONFIG_EDAC_AMD64` is enabled; Kconfig help text explicitly documents the debug injection interface.
- `MODULE_DEVICE_TABLE(x86cpu, ...)` makes supported families explicit.
- `amd64_edac_attr_groups` only includes debug/injection groups under `CONFIG_EDAC_DEBUG`, which is the main in-tree test/debug surface.
- The file contains strong bring-up signals such as informative controller-name logging, register dumps under debug, and explicit warnings when 32-bit builds or forced ECC enablement are used.
- No automated test harness is embedded here; realistic validation requires hardware-specific MCE generation or injection support.
