# Research: sources/linux/arch/x86/events/intel/uncore_snbep.c

## Purpose
This file is the main Intel server uncore PMU descriptor table and control implementation for a long line of x86 server platforms. It starts with Sandy Bridge-EP and Ivy Bridge-EP support, then extends the same uncore framework for Haswell/Broadwell Xeon, Knights Landing, Skylake Xeon, Snow Ridge, Ice Lake Xeon, Sapphire Rapids, Granite Rapids, and Diamond Rapids variants. Its job is to translate perf uncore events into the right MSR, PCI config-space, or MMIO programming model for each hardware block such as UBOX, CBOX/CHA, PCU, IMC, QPI/UPI, IIO, IRP, and free-running counter units.

## Important APIs And Data Structures
- `struct intel_uncore_type` is the core per-unit descriptor. Instances define unit name, counter widths, number of boxes, register offsets, event masks, constraints, sysfs format groups, discovery hooks, and the `struct intel_uncore_ops` method table used by the generic uncore layer.
- `struct intel_uncore_ops` supplies per-backend behavior such as `init_box`, `enable_box`, `disable_box`, `enable_event`, `disable_event`, `read_counter`, `hw_config`, `get_constraint`, `put_constraint`, topology setup, and cleanup.
- `struct event_constraint` tables such as `snbep_uncore_cbox_constraints`, `snbep_uncore_r2pcie_constraints`, and later-family variants limit which logical counters can host specific event encodings.
- `struct extra_reg` arrays such as `snbep_uncore_cbox_extra_regs` and `ivbep_uncore_cbox_extra_regs` describe auxiliary filter MSRs/config words that must be programmed for some events.
- `struct intel_uncore_extra_reg` state in `box->shared_regs[]` is used to arbitrate shared filter registers across concurrent events via spinlocks and packed reference counts.
- `struct uncore_event_desc` tables expose named sysfs events for units like IMC, QPI, and free-running IIO/IMC counters.
- `DEFINE_UNCORE_FORMAT_ATTR(...)` and the many `format_group` arrays define the perf sysfs `format/` ABI, mapping `config`, `config1`, and `config2` bitfields to user-visible attribute names.
- Topology helpers use `struct intel_uncore_topology`, `struct intel_uncore_pmu`, and discovery-unit trees to build per-die mapping data for IIO/UPI and later dynamic-discovery platforms.

## Control Flow
- Low-level box helpers implement the backend-specific PMON lifecycle. For early SNBEP hardware this includes `snbep_uncore_pci_*` and `snbep_uncore_msr_*` routines that freeze/unfreeze boxes, reset control state, program events, and read counters through PCI config space or MSRs.
- Event admission usually follows the generic uncore path into file-local `hw_config` and constraint callbacks. Examples:
  - `snbep_cbox_hw_config()` matches selected event encodings against `snbep_uncore_cbox_extra_regs`, computes a filter MSR target, and loads `event->hw.extra_reg`.
  - `__snbep_cbox_get_constraint()` arbitrates shared filter fields, only allowing events whose requested TID/NID/state/opcode masks are compatible with currently programmed shared state.
  - `snbep_pcu_hw_config()` and `snbep_pcu_get_constraint()` choose one of several PCU filter slots and may rewrite the event’s logical filter index when another slot is free.
  - `snbep_qpi_hw_config()` routes packet-match events to `config1`/`config2` match and mask registers, and `snbep_qpi_enable_event()` writes those extra registers before setting the enable bit.
- Family initialization is layered:
  - `snbep_uncore_cpu_init()` sets the MSR-backed type list and clamps CBOX count to available package cores.
  - `snbep_uncore_pci_init()` builds a PCI-bus-to-die map with `snbep_pci2phy_map_init()`, then publishes the SNBEP PCI type array and PCI driver.
  - Successor init functions such as `ivbep_uncore_pci_init()`, `knl_uncore_pci_init()`, `hswep_uncore_pci_init()`, `skx_uncore_pci_init()`, `snr_uncore_pci_init()`, `icx_uncore_pci_init()`, `spr_uncore_pci_init()`, `gnr_uncore_pci_init()`, and `dmr_uncore_pci_init()` either reuse the original mapping path or switch to discovery-table-driven composition while swapping in family-specific `intel_uncore_type` arrays.
- Later platforms add topology and dynamic composition:
  - `pmu_alloc_topology()`, `skx_pmu_get_topology()`, and family-specific callbacks like `skx_iio_topology_cb()` allocate per-die topology tables and derive sysfs-visible `dieN` bus mappings.
  - `pmu_set_mapping()` builds runtime sysfs attributes after topology discovery and removes them with `pmu_cleanup_mapping()`.
  - `uncore_get_uncores()` overlays family customizations on generic discovery output, while `uncore_type_customized_copy()` selectively copies only the feature overrides defined in this file.
  - `spr_update_device_location()` patches broken discovery information for SPR UPI/M3UPI by scanning real PCI devices and rebuilding discovery-unit trees at load time.

## Dependencies
- Internal headers: `uncore.h` provides the generic Intel uncore framework types, helper macros, global uncore arrays, and core accessors; `uncore_discovery.h` provides discovery-table structures and helpers for newer parts.
- Architecture headers: `<asm/cpu_device_id.h>` and `<asm/msr.h>` provide CPU identification and MSR read/write primitives.
- Kernel subsystems used heavily here include PCI enumeration/config-space access, topology and NUMA helpers, sysfs attribute construction, red-black trees for discovered unit storage, MMIO mapping with `ioremap()`, and locking primitives such as raw spinlocks and atomics.
- The code assumes integration with the generic perf uncore core that calls these `intel_uncore_ops` methods and exposes the described format and event descriptors to user space.

## Integration Points
- Exports CPU, PCI, and MMIO initialization entry points such as `snbep_uncore_cpu_init()`, `snbep_uncore_pci_init()`, `spr_uncore_cpu_init()`, `spr_uncore_pci_init()`, `spr_uncore_mmio_init()`, `gnr_uncore_*_init()`, and `dmr_uncore_pci_init()` for higher-level Intel uncore family selection code.
- Populates global framework pointers like `uncore_msr_uncores`, `uncore_pci_uncores`, `uncore_mmio_uncores`, and `uncore_pci_driver`, so the generic registration layer can instantiate PMUs and bind PCI drivers.
- Supplies sysfs schema through `format_group`, `attr_update`, named event descriptors, and dynamic mapping groups so perf tools can discover usable event syntax and topology mappings.
- Coordinates with extra-device registries such as `uncore_extra_pci_dev` for QPI/UPI filter programming and with discovery-unit trees for dynamically enumerated units on newer platforms.

## Risks
- Shared filter register arbitration is subtle. Mistakes in `get_constraint`/`put_constraint` logic can allow incompatible events to co-exist, corrupting measurements without obvious runtime failures.
- The file spans many microarchitectures and access modes in one compilation unit. Changes for one family can easily regress another due to reused helper macros, reused format attributes, or copied type templates.
- Several paths compensate for firmware or discovery-table defects at runtime. Those repairs depend on platform-specific constants and topology assumptions, so new SKUs can fail in ways that only appear on real hardware.
- PCI-bus-to-die mapping has fallback behavior for missing UBOX devices and special handling for `nr_node_ids > 8`; incorrect mapping would attach PMUs to the wrong socket/die and silently misattribute counts.
- MMIO free-running support depends on fixed physical base addresses and `ioremap()` success. Failure produces warning-only behavior in some cases, which can leave partial PMU availability.

## Test/Build Signals
- Build signals: this file relies on a large number of architecture- and config-dependent symbols from the x86 perf uncore framework, so successful compilation is a strong indication that structure layouts, helper APIs, and device IDs remain aligned.
- Runtime signals: sysfs `format/`, named `events/`, and dynamic `mapping` attributes are the main user-visible confirmation that the selected uncore types initialized correctly.
- Functional validation on real hardware would center on:
  - probing the matching PCI driver and PMU instances for each family,
  - verifying topology-derived mapping files report plausible die-to-bus assignments,
  - running `perf stat` against named uncore events and filter-bearing raw events,
  - checking counter multiplexing/constraint behavior when multiple events contend for shared filter registers.
- This source file itself contains no dedicated self-tests; correctness is primarily exercised through kernel build coverage and platform-specific perf validation on supported Intel server systems.
