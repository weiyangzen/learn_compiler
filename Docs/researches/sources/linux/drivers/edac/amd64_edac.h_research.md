# Research: sources/linux/drivers/edac/amd64_edac.h

## Purpose

This header defines the register map, family-specific constants, helper macros, and private state structures for the AMD64 EDAC driver. It is the internal hardware/model description layer that allows `amd64_edac.c` to support legacy DCT-based controllers, newer Zen UMC-based controllers, and GPU/APU HBM variants from one driver.

## Important APIs/Data Structures

- Register/bitfield macros for:
- legacy DRAM range, DHAR, DCT, DBAM, scrub, NB capability/config registers,
- UMC and SMN register offsets for Zen-era systems,
- GPU/HBM-specific address-selection helpers.
- Core state structures:
- `struct error_injection`: sysfs/debug injection parameters.
- `struct reg_pair`, `struct dram_range`: cached DRAM base/limit state.
- `struct chip_select`: cached base/mask arrays for one DCT/UMC.
- `struct amd64_umc`: per-UMC cached register state and DRAM type.
- `struct amd64_family_flags`: currently used to signal newer Zen register layouts.
- `struct amd64_pvt`: the main per-instance private state tying together family/model data, PCI siblings, ranges, chip-select caches, UMC state, controller name, and selected low-level ops.
- `struct err_info`: normalized EDAC error-report payload used after MCE decode.
- `struct ecc_settings`: per-node ECC reporting settings used when enabling/restoring ECC reporting.
- `struct low_ops`: the key polymorphic interface for per-family behavior, including address decode, hardware info collection, ECC capability checks, attribute setup, and error-info extraction.
- Helper APIs/macros:
- `amd64_read_pci_cfg()` / `amd64_write_pci_cfg()`
- address extraction helpers,
- cache disable/enable helpers used by injection code.

## Control Flow

The header’s control-flow role is indirect but important:

- `struct low_ops` defines how `amd64_edac.c` switches between DCT, UMC, and GPU behaviors without scattering architecture checks everywhere.
- `struct amd64_pvt` is the shared mutable state carried through probe, topology discovery, MCE decoding, scrub control, and teardown.
- Helper macros such as `for_each_chip_select()` and `for_each_umc()` encode the driver’s iteration model over hardware topology.

## Dependencies

- x86/AMD-specific kernel support: PCI northbridge functions, MSRs, machine-check data, SMN access, memory-controller topology.
- Closely coupled to `amd64_edac.c`; this is not a public header.
- Assumes stable architectural definitions across a large family range from K8 through modern Zen and AMD GPU/APU HBM nodes.

## Integration Points

- Serves as the contract between family-independent orchestration code and family-specific register handling.
- Encodes the data required to integrate MCE events with EDAC-core reports.
- Encodes the data required for sysfs/debug injection and scrub interfaces exposed by the implementation file.

## Risks

- The header is dense with family- and generation-specific bitfields. Mistakes here do not fail loudly; they can silently corrupt topology or error decode.
- Supporting CPUs, GPUs, and APUs in one abstraction set increases the chance of using a helper on the wrong hardware path.
- `struct low_ops` is powerful but brittle: every new family path must populate a coherent subset of callbacks.

## Test/Build Signals

- The existence of `struct low_ops`, `struct amd64_pvt`, and injection helpers is a strong signal that the implementation file is highly table- and callback-driven.
- There are no tests here. Validation depends on the implementation correctly selecting ops and interpreting the register macros for the active family/model.
