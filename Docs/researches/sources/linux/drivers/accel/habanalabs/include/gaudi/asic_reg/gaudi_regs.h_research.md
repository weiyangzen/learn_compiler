# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_regs.h

## Purpose
This header is the Gaudi ASIC register aggregation point for the habanalabs driver. It pulls together per-block register and mask headers for DMA engines, MME blocks, TPC blocks, NIC queue managers, router blocks, PSOC blocks, and related infrastructure, then adds a small set of Gaudi-specific register constants that are not sourced from the included generated headers.

## Important APIs/data structures
The file does not define functions or C structs. Its usable interface is a macro namespace composed of:

- Include-level composition of register maps such as `mme0_ctrl_regs.h`, `mme1_ctrl_regs.h`, `mme0_qm_regs.h`, `dma*_qm_regs.h`, `tpc*_cfg_regs.h`, and mask headers like `mme0_qm_masks.h`.
- Gaudi ECC helper offsets and masks:
  - `GAUDI_ECC_MEM_SEL_OFFSET`
  - `GAUDI_ECC_ADDRESS_OFFSET`
  - `GAUDI_ECC_SYNDROME_OFFSET`
  - `GAUDI_ECC_MEM_INFO_CLR_OFFSET`
  - `GAUDI_ECC_MEM_INFO_CLR_SERR_MASK`
  - `GAUDI_ECC_MEM_INFO_CLR_DERR_MASK`
  - `GAUDI_ECC_SERR0_OFFSET`
  - `GAUDI_ECC_DERR0_OFFSET`
- Standalone register address macros for synchronization managers, SIF/NIF router range protection windows, DMA interface response weights, selected MME queue-manager/global status addresses, MME SBAB and ACC sideband registers, PSOC efuse registers, PCIe wrapper/core registers, and PLL counters.

The closest thing to a data structure is the hierarchical naming convention. Prefixes such as `mmSYNC_MNGR_`, `mmSIF_RTR_`, `mmNIF_RTR_`, `mmMME0_`, `mmPCIE_`, and `mmPSOC_` encode block ownership and imply the hardware register bank layout.

## Control flow
There is no runtime control flow in the C sense. The file participates in build-time control flow through preprocessor expansion:

1. A consumer includes `gaudi_regs.h`.
2. The preprocessor transitively imports many per-block generated register and mask headers.
3. Code elsewhere can then use one umbrella include instead of including each hardware block header individually.
4. The locally defined macros cover exceptions or convenience aliases that sit outside the generated include set.

Operationally, the register groups imply expected driver flows:

- ECC handling flow: select memory, read syndrome/address, then clear SERR/DERR bits through `GAUDI_ECC_MEM_INFO_CLR_*`.
- Sync-manager flow: write SOB state and monitor payload/arm/status registers in the `mmSYNC_MNGR_*` banks.
- Router protection flow: program min/max windows and inspect `*_PROT_HIT_*` registers for AW/AR violations on SIF and NIF routers.
- Platform/bring-up flow: read or write PSOC, PCIe, and PLL-related registers during initialization, error handling, or telemetry.

## Dependencies
This file depends directly on the generated block headers it includes. Notable dependency classes:

- Core accelerator engines: DMA core/QM, MME control/QM, TPC config/QM.
- Memory and MMU support: `mmu_up_regs.h`, `stlb_regs.h`.
- Fabric and I/O: NIF/SIF router control headers, DMA interface headers, NIC QM headers, PCIe-related macros defined locally.
- Mask definitions: `dma0_qm_masks.h`, `mme0_qm_masks.h`, `tpc0_qm_masks.h`, `dma0_core_masks.h`, `tpc0_cfg_masks.h`, `psoc_global_conf_masks.h`.

The file also relies on `BIT()` for the ECC clear masks, so consumers need the normal kernel macro environment available.

## Integration points
This header is an integration layer between generated ASIC register descriptions and handwritten driver logic. Typical integration points are:

- Gaudi device initialization code that wants a single include for all block register symbols.
- Error-handling paths that inspect ECC, router protection, or PCIe/PSOC-related status.
- Low-level scheduler, command-submission, or synchronization code that references MME/TPC/DMA queue-manager and sync-manager addresses.
- Debug or telemetry code that reads PLL, efuse, or status counters.

Because it re-exports many block headers, it also establishes a shared naming vocabulary across habanalabs source files.

## Risks
- The file mixes generated includes with handwritten one-off register constants; drift between the two sources can create silent mismatches if the ASIC database changes.
- It exposes a very broad namespace. Macro collisions or accidental use of the wrong block symbol are easy in call sites that operate across multiple engines.
- Only selected MME1 QM macros are defined locally (`mmMME1_QM_GLBL_CFG0`, `mmMME1_QM_GLBL_STS0`), while other MME1 QM registers are not aggregated here. Consumers may incorrectly assume symmetry with `mme0_qm_regs.h`.
- Router and sync-manager constants are raw addresses without explanatory metadata, so callers must already know access widths, semantics, and reset expectations.
- This umbrella include can increase compile coupling; small call sites inherit visibility into a large amount of unrelated register state.

## Test/build signals
- The header has a normal include guard and is syntactically simple, so build success is mostly determined by whether all referenced headers exist and the kernel macro environment provides `BIT()`.
- The inclusion pattern signals that many of the dependent files are auto-generated register dumps rather than handwritten logic.
- There are no inline comments about validation or self-tests; confidence must come from downstream driver builds and runtime register access tests, not from this file itself.
