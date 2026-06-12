# Research: sources/linux/arch/powerpc/kernel/prom.c

## Purpose
This file is the core early-device-tree and firmware-discovery path for PowerPC. It validates and relocates the FDT, parses `/chosen` and memory topology, discovers CPU and feature information, reserves boot-time memory, initializes firmware/platform feature flags, and exposes later helpers for chip-id and physical CPU matching.

## Important APIs/Data Structures
- Global early-boot state:
  - `initial_boot_params`
  - `memory_limit`
  - `first_memblock_size`
  - `boot_cpu_count`, `boot_cpu_node_count`
  - PPC64-specific `iommu_is_off`, `iommu_force_on`, `tce_alloc_start/end`, `ppc64_rma_size`
- Device-tree/memory helpers:
  - `move_device_tree()`
  - `early_init_dt_scan_chosen_ppc()`
  - `early_init_dt_scan_memory_ppc()`
  - `early_init_dt_add_memory_arch()`
  - `early_reserve_mem_dt()`, `early_reserve_mem()`
  - `early_get_first_memblock_info()`
- CPU/feature discovery:
  - `scan_features()`, `check_cpu_features()`
  - `check_cpu_feature_properties()`
  - `early_init_dt_scan_cpus()`
  - `init_mmu_slb_size()`
  - `tm_init()`
- Top-level init: `early_init_devtree(void *params)`.
- Later helpers:
  - `of_get_ibm_chip_id()`
  - `cpu_to_chip_id()`
  - `arch_match_cpu_phys_id()`

## Control Flow
- `early_init_devtree()` is the main entrypoint:
  - verifies the incoming flat DT
  - scans root/model and optional RTAS/OPAL/ultravisor/fw-dump data
  - scans `/chosen` for initrd, memory limits, TCE allocation bounds, crashkernel info, and IOMMU toggles
  - scans memory nodes and builds memblock state
  - initializes jump labels, parses early params, enforces memory limits, and reserves kernel/crash/initrd/DT memory
  - may move the FDT if it overlaps forbidden regions or lies outside usable memory
  - scans CPU nodes to identify boot CPU, SMT/thread topology, and feature bits from DT properties
  - performs MMU/platform/paravirt/pkey/plpks/TM early initialization.
- CPU feature discovery combines:
  - direct feature properties like `altivec`, `ibm,vmx`, `ibm,dfp`
  - PAPR feature bitfields `ibm,pa-features` and `ibm,pi-features`
  - optional logical `cpu-version` override for architected partitions when DT CPU feature binding is not used.
- Memory discovery handles both standard memory nodes and pSeries dynamic reconfiguration memory (`ibm,dynamic-reconfiguration-memory`), with special handling for kdump usable-memory lists and IOMMU-off low-memory truncation.
- Reservation logic merges generic FDT reserved regions, `reserved-ranges`, initrd reservation, crashkernel/fadump reservations, and legacy 32-bit reserve-map compatibility.
- `tm_init()` can disable HTM via early parameter or delegate to `pnv_tm_init()`.
- Later runtime helpers walk OF parent chains to find `ibm,chip-id`, cache chip IDs per core, and compare logical CPUs to physical IDs during SMP/firmware interactions.

## Dependencies
- Generic OF/FDT core: `early_init_dt_verify()`, `of_scan_flat_dt()`, `of_get_flat_dt_prop()`, `fdt_*`.
- Memblock and crash/kdump/fadump infrastructure.
- PowerPC-specific firmware/platform setup: RTAS, OPAL, pSeries firmware features, epapr paravirt, pkeys, PLPKS, TM, MMU early init.
- CPU feature tables and CPU identification logic.

## Integration Points
- This file runs before most of the architecture is initialized; later PowerPC setup code depends on its memblock, CPU, and firmware feature results.
- `proc_powerpc.c`, PCI code, MMU code, SMP setup, and many platform-specific subsystems all consume state established here.
- `cpu_to_chip_id()` and `arch_match_cpu_phys_id()` are runtime helpers used after early boot by SMP and firmware-facing logic.

## Risks
- This file executes before most safety nets exist; mistakes usually panic the kernel or corrupt early boot state.
- Memory-limit, reserve-map, and DT-relocation logic interact with crashkernel/initrd/kexec paths, making off-by-one or ordering mistakes particularly dangerous.
- CPU feature discovery can alter `cur_cpu_spec`; incorrect DT properties may enable or disable major ISA/MMU features globally.
- Several branches are platform/config specific, so coverage gaps across pSeries, PowerNV, 32-bit, radix/hash MMU, and relocatable-kernel builds are a real risk.

## Test/Build Signals
- Build signals: multiple `early_param` handlers and many `__init` early-boot entry points.
- Runtime signals:
  - early boot logs around memory limits, CPU identification, and DT relocation
  - successful initrd/crashkernel/fadump reservation behavior
  - correct boot CPU identification and SMT topology on SMP systems
  - HTM enable/disable behavior through `ppc_tm=` and platform-specific firmware feature discovery.
