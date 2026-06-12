# Research: sources/linux/arch/x86/events/intel/uncore_snb.c

## Purpose
`uncore_snb.c` houses the large family of client-style Intel uncore backends spanning Nehalem, Sandy Bridge, Ivy Bridge, Haswell, Broadwell, Skylake, Ice Lake, Tiger Lake, Alder Lake, Lunar Lake, Panther Lake, Nova Lake, and related derivatives. It defines static uncore type tables, IMC PCI/MMIO freerunning PMUs, model-specific register layouts, and CPU-family init hooks that publish the right uncore type arrays.

## Important APIs/Data Structures
- Register and event-mask macros (`SNB_UNC_*`, `NHM_UNC_*`, `ADL_UNC_*`, `LNL_UNC_*`, `PTL_UNC_*`, `NVL_UNC_*`) capture the per-generation MSR and MMIO layouts.
- Common client uncore MSR ops are implemented by `snb_uncore_msr_enable_event()`, `snb_uncore_msr_disable_event()`, `snb_uncore_msr_init_box()`, and related Skylake/Alder Lake/Meteor Lake/Lunar Lake variants.
- Static `struct intel_uncore_type` objects describe a wide range of blocks: Cbox/ARB/clockbox variants for multiple client generations, IMC programmable and freerunning MMIO PMUs, Lunar Lake HBO/SNCU, Panther Lake IA core bridge/Santa, and others.
- CPU init hooks such as `snb_uncore_cpu_init()`, `skl_uncore_cpu_init()`, `icl_uncore_cpu_init()`, `tgl_uncore_cpu_init()`, `adl_uncore_cpu_init()`, `mtl_uncore_cpu_init()`, `lnl_uncore_cpu_init()`, `ptl_uncore_cpu_init()`, and `nvl_uncore_cpu_init()` select and patch the active type arrays.
- PCI/MMIO IMC support uses helpers like `snb_uncore_imc_event_init()`, `snb_uncore_imc_read_counter()`, `tgl_uncore_get_mc_dev()`, `uncore_get_box_mmio_addr()`, `tgl_uncore_imc_freerunning_init_box()`, and `adl_uncore_imc_init_box()`.
- `imc_uncore_find_dev()` and `imc_uncore_pci_init()` choose the correct IMC PCI driver based on discovered desktop/mobile PCI IDs.

## Control Flow
- `uncore.c` calls one of the exported `*_uncore_cpu_init()`, `*_uncore_pci_init()`, or `*_uncore_mmio_init()` functions based on the CPU model match table. Those functions primarily set global `uncore_*_uncores` pointers and patch per-generation type parameters such as `num_boxes`, register offsets, or ops tables.
- Early-generation client/server-lite MSR backends are straightforward: box init enables a global control MSR, event enable writes `config | enable_bit`, and the generic uncore core handles scheduling and polling.
- The file reuses and mutates shared `struct intel_uncore_type` objects aggressively. For example, later generation init hooks update box counts via runtime detection (`icl_get_cbox_num()`), swap ops tables, or replace register bases to match new model layouts.
- IMC PCI support implements a custom PMU for legacy freerunning counters. `snb_uncore_imc_event_init()` whitelists supported event IDs, converts them into the generic freerunning encoding, preassigns `event_base`, and bypasses group validation. Counter reads use 32-bit MMIO because the hardware counters are packed back-to-back.
- `imc_uncore_pci_init()` selects a generation-appropriate PCI ID table/driver, then `uncore.c`'s generic PCI layer binds matching devices and associates them with the single IMC uncore type.
- Tiger Lake and newer client platforms move many counters into MMIO. `tgl_*_uncore_mmio_init()`, `adl_uncore_mmio_init()`, `lnl_uncore_mmio_init()`, and `ptl_uncore_mmio_init()` publish MMIO-backed type arrays whose box init functions locate BARs or SAFBAR windows and `ioremap()` the corresponding regions.
- Panther Lake and Nova Lake combine static MSR types with discovery-assembled MMIO arrays. `ptl_uncore_mmio_init()` uses `uncore_get_uncores()` to merge discovery-defined types with one extra freerunning IMC type.

## Dependencies
- Depends on the generic uncore runtime (`uncore.c`) and, for discovery-augmented paths, on `uncore_discovery.c`.
- Uses PCI enumeration, config-space reads, MMIO mapping, x86 MSR access, topology helpers, and generic freerunning-counter support from `uncore.h`.
- Shares event descriptions and PMU ops patterns with the rest of the perf/x86 uncore subsystem.

## Integration Points
- Provides the bulk of CPU-family-specific init hooks consumed by the `intel_uncore_match` table in `uncore.c`.
- Supplies static type arrays for MSR, PCI, and MMIO backends and selectively combines them with discovery-generated types.
- Exposes user-visible sysfs PMUs for many client uncore blocks, including IMC bandwidth counters with scale/unit metadata.
- Reuses generic MMIO event enable/disable logic from `uncore_discovery.c` for several newer MMIO blocks.

## Risks
- This file mutates shared static type descriptors across multiple init hooks. If multiple init paths ever ran in the same boot path or future refactors reused objects incorrectly, state bleed-through would be easy to introduce.
- Model coverage is broad and heterogeneous. Small changes to common helpers can affect many generations with different counter widths, global control semantics, or BAR layouts.
- Legacy IMC freerunning support depends on synthetic event encoding conversion and 32-bit MMIO reads; generic read paths are explicitly unsafe for that hardware.
- Newer client MMIO support relies on locating the right memory-controller device or BAR. Missing or disabled BARs degrade functionality at runtime rather than compile time.
- Discovery-assisted Panther Lake/Nova Lake paths now mix static and discovered type construction, increasing the chance of mismatched indices or extra-uncores ordering issues.

## Test/Build Signals
- Build signals: this file must compile across many kernel configurations using PCI, MMIO, and MSR helpers. Exported init symbols are referenced from `uncore.h` and `uncore.c`.
- Runtime signals: successful PMU registration should reflect the expected per-generation block names and box counts; IMC PMUs should expose event scale/unit metadata; MMIO-backed blocks should avoid ioremap warnings and invalid BAR messages.
- High-value validation areas include runtime Cbox count detection, legacy IMC bandwidth event reads, MMIO box address derivation on recent client parts, and platform-specific register-base patching in Panther Lake/Nova Lake init hooks.
