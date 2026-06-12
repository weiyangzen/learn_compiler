# Research: sources/linux/arch/alpha/kernel/core_wildfire.c

## Purpose
This file implements Wildfire chipset support: topology probing across QBB/PCA fabric, hose initialization, PCI config access, DMA window programming, and Wildfire-specific machine-check entry behavior. It is the platform layer that discovers physical Wildfire resources and exposes them as Linux PCI hoses.

## Important APIs/Data Structures
- Global masks/maps such as `wildfire_hard_qbb_map`, `wildfire_soft_qbb_map`, `wildfire_pca_mask`, `wildfire_cpu_mask`, and `wildfire_mem_mask`: cached hardware topology discovered from QSA/QSD/GP/IOP blocks.
- `wildfire_init_hose()`: allocates and programs one hose, including resource ranges and two DMA translation arenas.
- `wildfire_hardware_probe()`: reads fabric registers and constructs software-visible maps of QBBs, GP presence, CPUs, memory, IOPs, and PCA availability.
- `wildfire_init_qbb()` / `wildfire_init_pca()`: hierarchical bring-up helpers used after probe.
- `wildfire_pci_tbi()`: flushes hose PCI TLB state by reading the flush CSR.
- `wildfire_read_config()` / `wildfire_write_config()` and `wildfire_pci_ops`: PCI config-space implementation.
- Debug dump helpers behind `DEBUG_DUMP_*` switches.

## Control Flow
`wildfire_init_arch()` first widens the global I/O resource limit, then calls `wildfire_hardware_probe()` to determine which QBBs and PCAs exist. It then iterates all possible QBB numbers and initializes each present QBB, which in turn initializes present PCAs and both hoses behind each PCA. Hose initialization allocates a `pci_controller`, reserves IO/MEM resources, creates ISA and PCI scatter-gather arenas, programs four DMA windows, and flushes the hose TLB. Runtime config accesses use the shared `mk_conf_addr()` helper plus load/store based CSR accesses. Machine checks only perform generic barrier/drain/release work and forward summary reporting through `process_mcheck_info()`.

## Dependencies
- Wildfire register and topology macros from `<asm/core_wildfire.h>` and `<asm/io.h>`.
- Common PCI allocation/IOMMU helpers from `"pci_impl.h"` and `"proto.h"`.
- Alpha SMP and machine-check helpers from `<asm/smp.h>` and `"proto.h"`.
- Global direct-map variables `__direct_map_base` and `__direct_map_size`.

## Integration Points
- Exposes `wildfire_pci_ops` and `wildfire_pci_tbi` to the Alpha machine-vector layer.
- Populates standard `pci_controller` objects for the generic Alpha PCI enumeration path.
- Uses generic resource trees `ioport_resource` and `iomem_resource`.
- Shares machine-check processing with `irq_alpha.c` via `process_mcheck_info("WILDFIRE", ...)`.
- Hardware mask globals are potential inputs for other Wildfire-specific platform code outside this file.

## Risks
- Probe logic assumes fabric register encodings are correct and stable; a wrong bit interpretation corrupts the entire QBB/PCA discovery model.
- Hose numbering packs `(qbb << 3) + hose`, so downstream code must preserve the same encoding.
- DMA windows are hard-coded, including a fixed 128 MB SG region for window 3; large-memory or unusual devices may stress these assumptions.
- `wildfire_kill_arch()` is empty, so there is no firmware-state restoration equivalent to Tsunami.
- Machine-check handling explicitly leaves PCI error clearing as `FIXME`, which may complicate repeated error scenarios.

## Test/Build Signals
- Build signals: compilation requires Wildfire register structures/macros and publishes `wildfire_pci_ops`.
- Runtime signals: resource reservation failures print hose-specific errors; optional debug paths dump topology and CSR state; machine checks are tagged `"WILDFIRE"`.
- No dedicated tests are present; validation is successful topology discovery, PCI enumeration across all discovered QBB/hoses, and stable DMA/interrupt behavior.
