# Research: sources/linux/arch/parisc/include/asm/pdcpat.h

## Purpose
Architecture header that defines PARISC PAT firmware service numbers and data structures for cell, CPU, memory, and fabric queries.

## Important APIs/Data Structures
Named structures: `struct pdc_pat_cell_num`, `struct pdc_pat_cpu_num`, `struct pdc_pat_mem_retinfo`, `struct pdc_pat_mem_cell_pdt_retinfo`, `struct pdc_pat_mem_read_pd_retinfo`, `struct pdc_pat_mem_phys_mem_location`, `struct pdc_pat_pd_addr_map_entry`, `struct pdc_pat_cell_mod_maddr_block`. Typedefs/aliases: `pdc_pat_cell_mod_maddr_block_t`. Primary exported declarations: `pdc_pat_get_irt_size`, `pdc_pat_get_irt`, `pdc_pat_get_PDC_entrypoint`, `pdc_pat_chassis_send_log`, `pdc_pat_cell_get_number`, `pdc_pat_cell_num_to_loc`, `pdc_pat_cpu_get_number`, `pdc_pat_io_pci_cfg_read`, `pdc_pat_io_pci_cfg_write`, `pdc_pat_mem_pdt_info`. Important macros/constants: `PDC_PAT_CELL`, `PDC_PAT_CELL_GET_NUMBER`, `PDC_PAT_CELL_GET_INFO`, `PDC_PAT_CELL_MODULE`, `PDC_PAT_CELL_SET_ATTENTION`, `PDC_PAT_CELL_NUMBER_TO_LOC`, `PDC_PAT_CELL_WALK_FABRIC`, `PDC_PAT_CELL_GET_RDT_SIZE`, `PDC_PAT_CELL_GET_RDT`, `PDC_PAT_CELL_GET_LOCAL_PDH_SZ`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `linux/types.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `__ASSEMBLER__`, `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
