# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_047d726caf64_0001: lines 1-4332
- chunk_c33f0814d4b8_0002: lines 4333-8833
- chunk_fc971f983b83_0003: lines 8834-13502
- chunk_246dc66af4b7_0004: lines 13503-18088
- chunk_dac229f131af_0005: lines 18089-22768
- chunk_b18f0dc1a7fd_0006: lines 22769-27901
- chunk_ce23eac4ec43_0007: lines 27902-32833
- chunk_26f587102536_0008: lines 32834-37759
- chunk_fa808fdc6ff9_0009: lines 37760-42845
- chunk_089ea478de10_0010: lines 42846-45067

## Synthesized Findings

### chunk_047d726caf64_0001 lines 1-4332

# Chunk Research: chunk_047d726caf64_0001

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 1-4332

## Scope and Role

This chunk is the beginning of an auto-generated Gaudi2 Linux driver register block map. It contains the SPDX/copyright prologue, the include guard `GAUDI2_BLOCKS_LINUX_DRIVER_H_`, and preprocessor constants for Gaudi2 DCORE/TPC block base addresses, maximum offsets, and address-space section sizes.

The visible range is entirely declarative data. It defines no C functions, structs, enums, inline helpers, or runtime control flow. Its contract is a macro namespace consumed by Gaudi2 driver code to locate MMIO register blocks for Tensor Processor Core (TPC) engines and their embedded debug, configuration, queue-manager, and command-stream sub-blocks.

Within lines 1-4332 there are 1,439 `mm..._BASE` address macros, each normally paired with `<block>_MAX_OFFSET` and `<block>_SECTION` macros. The chunk covers complete block groups for `DCORE0_TPC0` through `DCORE0_TPC6`, `DCORE1_TPC0` through `DCORE1_TPC5`, and `DCORE2_TPC0` through `DCORE2_TPC4`. It then starts `DCORE2_TPC5` and stops after `DCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_2_SECTION`.

## Visible APIs and Data Contract

- Public macro API: every visible `mmDCORE..._BASE` macro expands to an unsigned 64-bit literal with `ull` suffix, for example `mmDCORE0_TPC0_ROM_TABLE_BASE 0x0ull` and `mmDCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_2_BASE 0x2A410A0ull`.
- Companion range metadata: non-`mm` macros with `_MAX_OFFSET` describe the maximum register offset expected inside a block, while `_SECTION` values describe the mapped/partitioned section span allocated for that block family.
- Naming hierarchy: macro names encode `DCORE<n>`, `TPC<n>`, and sub-block family. Visible sub-blocks include `ROM_TABLE`, `EML_SPMU`, `EML_ETF`, `EML_STM`, `EML_CTI`, `EML_FUNNEL`, `EML_BUSMON_0..3`, `QM_ARC_RTT`, `EML_CFG`, `EML_TPC_CFG`, `EML_QM_DCCM`, `EML_QM_ARCAUX`, `EML_TPC_QM`, and `EML_CS`.
- TPC configuration windows include repeated tensor and sync-object regions: `EML_TPC_CFG_KERNEL_TENSOR_0..15`, `EML_TPC_CFG_KERNEL_SYNC_OBJECT`, `EML_TPC_CFG_KERNEL`, `EML_TPC_CFG_QM_TENSOR_0..15`, `EML_TPC_CFG_QM_SYNC_OBJECT`, `EML_TPC_CFG_QM`, `EML_TPC_CFG_AXUSER`, and `EML_TPC_CFG_SPECIAL`.
- TPC queue-manager windows include `QMAN_WR64_BASE_ADDR0..15`, secured/non-secured `AXUSER`, `DBG_HBW`, `DBG_LBW`, `CGM`, and `SPECIAL`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution: consumers include this header, select a macro by DCORE/TPC/sub-block identity, and use the literal address or range metadata in register access tables and MMIO calculations.

The data itself is highly regular. Each full TPC group starts with low debug/trace blocks, moves through configuration and queue-manager sub-windows, and ends with `EML_CS`. The base address stride between consecutive TPC groups is generally `0x200000`, and DCORE groupings advance at larger aligned boundaries. This regularity is implicit in the generated macro values rather than expressed as code.

## State

The persistent state represented here is the Gaudi2 hardware address map as seen by the Linux driver. Important visible state includes:

- `DCORE0_TPC0` begins at `0x0` and ends its visible group with `mmDCORE0_TPC0_EML_CS_BASE 0x1FF000ull`.
- Complete DCORE0 TPC groups progress through `DCORE0_TPC6`, whose `EML_CS` base is `0xDFF000ull`.
- Complete DCORE1 TPC groups cover `DCORE1_TPC0` through `DCORE1_TPC5`, from `0x1000000ull` through the `DCORE1_TPC5_EML_CS` base at `0x1BFF000ull`.
- Complete DCORE2 TPC groups cover `DCORE2_TPC0` through `DCORE2_TPC4`, from `0x2000000ull` through the `DCORE2_TPC4_EML_CS` base at `0x29FF000ull`.
- Partial `DCORE2_TPC5` state begins at line 4282 with `mmDCORE2_TPC5_ROM_TABLE_BASE 0x2A00000ull` and reaches TPC CFG kernel tensor 2 at lines 4330-4332.

Several section sizes are intentionally larger than their immediate max offsets because they reserve a broader window for a generated block family. Examples include `QM_ARC_RTT_SECTION 0x35000`, tensor sections of `0x5000`, sync-object sections of `0x8000`, queue-manager `SPECIAL_SECTION 0x1B2180`, and command-stream sections of `0x1000`.

## Dependencies

This header has no local includes in the visible range, but it depends on the generated Gaudi2 ASIC register naming scheme staying aligned with other generated headers under `include/gaudi2/asic_reg/`.

Visible local consumers include:

- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c`, which maps coresight components such as STM, ETF, funnel, bus monitor, and SPMU IDs to these `mm..._BASE` macros.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`, which uses TPC configuration bases such as `mmDCORE0_TPC0_EML_CFG_BASE` in device initialization/control tables.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight_regs.h`, which computes per-register offsets by subtracting these block bases from generated register-address macros.

The macros are therefore foundational constants for register access, debug routing, queue-manager setup, and offset calculations elsewhere in the driver.

## Risks and Invariants

- This file is marked auto-generated and "DO NOT EDIT"; manual changes risk desynchronizing the Linux driver from the hardware register database that produced the map.
- Address literals must remain 64-bit unsigned values. Truncating them to 32-bit types in consumers would become more dangerous in later chunks where higher addresses appear, and this chunk already establishes the `ull` convention.
- The `_BASE`, `_MAX_OFFSET`, and `_SECTION` triplets form an implicit schema. Consumers that assume every block is exactly `SECTION == MAX_OFFSET` would be wrong for many windows.
- The chunk contains repeated definitions of names such as `DCORE*_TPC*_EML_CFG_SPECIAL_SECTION` near TPC CFG tensor 0 entries. They currently repeat the same value, but duplicate macro definitions can produce warnings or hide generator mistakes if values ever diverge.
- The chunk boundary is not a semantic boundary. It cuts through `DCORE2_TPC5`, so any per-TPC completeness analysis must merge this with the next chunk before declaring `DCORE2_TPC5` complete.
- Offsets and sections are only bounds metadata; they do not validate whether an individual register access is legal, initialized, privileged, or safe for the current device state.

## Unresolved Cross-Chunk References

- `DCORE2_TPC5` continues after line 4332. The next chunk should contain `DCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_3` onward, the rest of its TPC CFG/QM windows, and its `EML_CS` terminator.
- Later chunks are needed to cover additional DCORE/TPC groups, non-TPC engines, NIC/debug blocks, and the final `#endif` for the header guard.
- Per-register definitions such as `*_CTRL_REG`, `*_DBG_CNT_*`, and detailed field masks are not in this chunk; they live in other generated Gaudi2 register headers.
- Runtime behavior for how these bases are selected, remapped, or accessed is outside this header and must be read in Gaudi2 driver implementation files such as `gaudi2.c` and `gaudi2_coresight.c`.


### chunk_c33f0814d4b8_0002 lines 4333-8833

# Chunk Research: chunk_c33f0814d4b8_0002

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`  
Line range: 4333-8833

## Scope

This chunk is a generated Gaudi2 Linux-driver register block map. It contains 4,501 preprocessor `#define` lines, all describing hardware block base addresses, maximum register offsets, and address-space section sizes. There is no executable C control flow, no functions, and no local data structures; the chunk's API is the macro namespace exported to driver code through `gaudi2_regs.h`.

Each register block is represented as a triplet:

- `mm<block>_BASE`: 64-bit MMIO base address literal with `ull` suffix.
- `<block>_MAX_OFFSET`: maximum offset expected within the block.
- `<block>_SECTION`: section span or stride used by block-range logic.

The chunk starts in the middle of `DCORE2_TPC5` and ends in the middle of `DCORE0_RTR2`. Complete interpretation therefore depends on neighboring chunks.

## APIs And Macro Surface

The exported symbols in this range cover these macro families:

- Partial `DCORE2_TPC5` EML/TPC configuration and queue-manager space, from `mmDCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_3_BASE` at line 4333 through `mmDCORE2_TPC5_EML_CS_BASE` at line 4516.
- Full `DCORE3_TPC0` through `DCORE3_TPC5` EML TPC maps. Each block exposes ROM table, trace/debug components (`SPMU`, `ETF`, `STM`, `CTI`, `FUNNEL`, `BUSMON_*`), `QM_ARC_RTT`, EML config, kernel/QM tensor windows, sync-object windows, AXUSER/special regions, QM DCCM/ARCAUX, TPC QM WR64 base-address slots 0-15, debug/CGM/special regions, and EML CS.
- `DCORE0_TPC0` through `DCORE0_TPC6` QM/control-interface maps. These include QM DCCM, ARC AUX, QMAN WR64 base-address slots 0-15, AXUSER secured/nonsecured, debug HBW/LBW, CGM, core/special blocks, and master-interface regions for round-robin shared/private HBW/LBW, E2E credit, AXUSER, debug, core, and special.
- `DCORE0_HMMU0` through `DCORE0_HMMU3` maps for MMU, STLB, scramble output, and master-interface subregions.
- `DCORE0_MME` map for MME QM ARC/DCCM/AUX/duplicate-engine blocks, MME QM QMAN/AXUSER/debug/CGM/special, low/high MME control windows, EU BIST, MME control master interface, QM ARC ACP engine, SBTE0-SBTE4, accumulator, and writeback interfaces WB0/WB1.
- `DCORE0_SYNC_MNGR` map for sync-manager objects, global registers, and master-interface subregions.
- `DCORE0_HIF0` through `DCORE0_HIF3` base and special windows.
- `DCORE0_RTR0`, `DCORE0_RTR1`, and partial `DCORE0_RTR2` router maps for control, H3, master interface, address decoder, router status, transaction status, special, and debug-address windows.

The visible address ranges run from `0x2A410F0ull` at the chunk start to `0x4154700ull` at the chunk end. Major block starts include `DCORE3_TPC0` at `0x3000000ull`, `DCORE0_TPC0` at `0x4000000ull`, `DCORE0_HMMU0` at `0x4080000ull`, `DCORE0_MME` at `0x40C0000ull`, `DCORE0_SYNC_MNGR_OBJS` at `0x4100000ull`, `DCORE0_HIF0` at `0x4120000ull`, and `DCORE0_RTR0` at `0x4140000ull`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include these macros by name and use them as constants for MMIO address calculations, register-range validation, debug dumping, or generated register tables.

The logical flow of the file is address ordered:

1. Finish the previous chunk's `DCORE2_TPC5` TPC EML/QM map.
2. Enumerate six `DCORE3_TPC*` EML TPC instances with a regular `0x200000` stride between TPC base ranges.
3. Switch to `DCORE0` blocks beginning with seven TPC QM/master-interface maps.
4. Enumerate four HMMU instances with `0x10000` spacing.
5. Define the larger `DCORE0_MME` complex, including repeated shadow-control and SBTE/writeback subpatterns.
6. Continue through sync manager, HIF, and router blocks.
7. Stop before completing `DCORE0_RTR2`; its `SPECIAL`, `DBG_ADDR`, and subsequent `DCORE0_RTR3` definitions are outside this requested slice.

## State And Data Model

The chunk is stateless at runtime. Its "state" is the compile-time register-address model encoded in the macro names and numeric constants.

Important structural patterns:

- TPC tensor windows use numbered `KERNEL_TENSOR_0..15` and `QM_TENSOR_0..15` subregions with consistent naming. The chunk begins at `DCORE2_TPC5` tensor 3, so tensor 0-2 for that block are defined before this range.
- QMAN WR64 base-address slots are exposed as `QMAN_WR64_BASE_ADDR0_BASE` through `...ADDR15_BASE`, usually spaced by 8 bytes and paired with broad `MAX_OFFSET`/`SECTION` values.
- Master-interface maps repeat `RR_SHRD_HBW`, `RR_PRVT_HBW`, `RR_SHRD_LBW`, `RR_PRVT_LBW`, `E2E_CRDT`, `AXUSER`, `DBG_HBW`, `DBG_LBW`, `CORE_HBW`, `CORE_LBW`, and `SPECIAL`.
- MME control state has low control registers plus high-control shadows `SHADOW_0` through `SHADOW_3`, each containing base-address, non-tensor, tensor A/B/COUT, AGU input, AGU COUT, and non-tensor-end regions.
- Router blocks repeat status groups for HBW/LBW read/write request/response, HBW MFIFO, E2E read/write, and RTR HBW/LBW/E2E transaction status.

The macro values are hardware ABI. Any consumer expects exact names and addresses, and no type checking exists beyond the C preprocessor and integer literal width.

## Dependencies

This header is included by `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`, making these macros part of the broader Gaudi2 ASIC register namespace.

The chunk depends on:

- The surrounding generated header for include guards, license comments, and adjacent block definitions.
- Driver code and generated register-access code that know the `mm..._BASE`, `..._MAX_OFFSET`, and `..._SECTION` naming convention.
- Hardware documentation or generation inputs that define the Gaudi2 DCORE/TPC/HMMU/MME/sync/HIF/router address map.
- Neighboring chunks for complete block coverage at both boundaries.

No local Linux APIs, kernel helpers, structs, functions, or external libraries are referenced directly in this line range.

## Risks And Edge Cases

- Manual edits are high risk because this is a generated hardware register map. A single wrong address, suffix, or macro name can misdirect MMIO accesses or break register dump/range logic.
- The requested chunk begins mid-block. `DCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_0_BASE` through tensor 2 and likely earlier `DCORE2_TPC5` regions are outside this range, so block completeness cannot be verified from this chunk alone.
- The requested chunk ends mid-block. `DCORE0_RTR2_SPECIAL_BASE`, `DCORE0_RTR2_DBG_ADDR_BASE`, `DCORE0_RTR2_DBG_ADDR_SPECIAL_BASE`, and `DCORE0_RTR3` start immediately after line 8833.
- Several blocks are generated from repeated templates. Copy/paste or generator defects can be hard to spot because most names differ only by dcore, TPC, HMMU, router, shadow, or slot index.
- Some `SECTION` values are much larger than the nearby `MAX_OFFSET`, and some special sections bridge to later address windows. Consumers must use the intended field semantics instead of assuming `SECTION == MAX_OFFSET` or exact block size.
- Macro names are globally visible preprocessor symbols. Collisions or partial redefinitions elsewhere would not be scoped by C namespaces.
- All addresses use unsigned long long literals. Consumers that narrow to 32-bit types or signed integers could truncate or miscompare ranges.

## Unresolved Cross-Chunk References

- Prior chunks define the beginning of `DCORE2_TPC5`, including tensor 0-2 and any pre-EML/QM regions needed to describe that block fully.
- Later chunks complete `DCORE0_RTR2` with special/debug-address windows and continue into `DCORE0_RTR3` and additional router/DCORE blocks.
- The generator source for this header is not visible in this chunk, so the origin of duplicated patterns, section sizing rules, and any intentional irregularities must be confirmed elsewhere.
- The actual read/write sites that consume these macros are outside this file slice; this chunk alone cannot prove which blocks are used for initialization, debugfs dumps, fault handling, or register allowlists.
- Bitfield-level register definitions are not present here. These block-level base addresses must be correlated with lower-level register offset headers to understand individual register semantics.


### chunk_fc971f983b83_0003 lines 8834-13502

# Chunk Research: chunk_fc971f983b83_0003

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 8834-13502

## Scope and Role

This chunk is part of an auto-generated Gaudi2 Linux-driver register block map. It contains preprocessor constants only: no C functions, structs, enums, or executable logic are defined in the visible range. The constants describe memory-mapped hardware block windows using a repeated three-macro contract:

- `mm..._BASE`: absolute block base address, emitted as an unsigned long long literal.
- `..._MAX_OFFSET`: maximum register offset expected within that block window.
- `..._SECTION`: size or stride-like section span used by address-map consumers.

The chunk starts in the middle of the `DCORE0_RTR2` router definitions and ends in the middle of `DCORE1_SRAM0` debug-counter definitions. Most of the range is a dense register inventory for `DCORE0` router/SRAM/EDMA/VDEC blocks and `DCORE1` TPC/HMMU/MME/SYNC/HIF/router/SRAM blocks.

## Visible APIs and Register-Map Surface

- `DCORE0_RTR2` tail entries at lines 8834-8844 complete the visible part of router 2 with `RTR_E2E_XACT_STAT`, `SPECIAL`, `DBG_ADDR`, and `DBG_ADDR_SPECIAL` constants.
- `DCORE0_RTR3` through `DCORE0_RTR7` define complete repeated router maps. Each router exposes control, H3, master-interface arbitration/debug/core/AXUSER/E2E-credit windows, address decoders, local router status counters for HBW/LBW read/write request/response paths, E2E counters, transaction statistics, special windows, and debug-address windows.
- `DCORE0_SRAM0` through `DCORE0_SRAM7` define SRAM bank and SRAM-router windows plus debug-counter windows for north/south/local HBW/LBW counters and HBW/LBW request/response link-layer stat counters.
- `DCORE0_EDMA0` and `DCORE0_EDMA1` expose DMA queue-manager and core windows, including QM DCCM, ARC AUX, QMAN WR64 base address slots 0-15, secured/non-secured AXUSER, HBW/LBW debug windows, CGM, core context AXUSER/context, KDMA CGM, and EDMA master-interface windows.
- `DCORE0_DEC0`/`DCORE0_DEC1` and `DCORE0_VDEC0`/`DCORE0_VDEC1` expose video decode command/VSI/L2C windows, VDEC bridge control and MSIX/decoder AXUSER windows, VDEC control, and VDEC master-interface windows.
- `DCORE1_TPC0` through `DCORE1_TPC5` define TPC queue-manager, configuration, kernel tensor 0-15, kernel sync object, kernel config, QM tensor 0-15, QM sync object, QM config, config AXUSER/special, and TPC master-interface windows.
- `DCORE1_HMMU0` through `DCORE1_HMMU3` define MMU, STLB, scramble-output, and HMMU master-interface windows.
- `DCORE1_MME` is the largest visible family. It includes MME QM ARC DCCM/AUX/duplicate-engine/QMAN/AXUSER/debug/CGM windows, low/high control and tensor/AGU subwindows, SBTE/CTRL/LBW/QM-side blocks, ACC windows, writeback windows, and multiple MME master-interface maps.
- `DCORE1_SYNC_MNGR` defines synchronization manager object, global, global-special, and master-interface windows.
- `DCORE1_HIF0` through `DCORE1_HIF3` define host-interface base and special windows.
- `DCORE1_RTR0` through `DCORE1_RTR7` repeat the same router macro pattern seen for `DCORE0_RTR3` through `DCORE0_RTR7`.
- `DCORE1_SRAM0` begins at line 13471 and is only partially visible through `DCORE1_SRAM0_DBG_CNT_L_LBW_DBG_CNT_MAX_OFFSET` at line 13502.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by code elsewhere in the driver, likely for register access, address-range validation, block enumeration, debug dumps, reset handling, or hardware error collection.

The implicit flow is address-map traversal: consumers select a hardware block macro family, add register offsets to the `mm..._BASE` value, and use `MAX_OFFSET`/`SECTION` metadata to bound or stride generated register ranges. Repeated block families imply that generic code can derive similar behavior for each instance by changing the DCORE/block/index prefix.

## State and Data Model

- The state represented here is hardware address state, not software state.
- Addresses progress in large aligned regions: visible `DCORE0` definitions cover roughly `0x4154E80` through `0x41F5E80`, then visible `DCORE1` definitions cover `0x4200000` through `0x4382600`.
- Most complete register windows follow a strict triplet shape: one `mm..._BASE`, one `..._MAX_OFFSET`, and one `..._SECTION`.
- Many replicated blocks are instance-indexed by suffixes such as `RTR0`-`RTR7`, `SRAM0`-`SRAM7`, `TPC0`-`TPC5`, `HMMU0`-`HMMU3`, `EDMA0`-`EDMA1`, and `VDEC0`-`VDEC1`.
- Common section values carry recurring meaning across families: `0xE800` for standard block windows, `0x1800` for many special windows, `0x8000` for wide replicated/debug/QMAN windows, `0x2000`/`0x2800` for master-interface arbitration and E2E-credit regions, and larger family-specific spans such as MME and sync-manager object regions.

## Dependencies

- This header depends on the include guard and generated-file contract established earlier in the file. It is not self-describing beyond macro names and numeric constants.
- Consumers depend on exact macro spellings. There are no typed wrappers, namespace boundaries, or compile-time validation around these constants.
- The block names encode Gaudi2 hardware concepts: DCORE, TPC, MME, HMMU, EDMA, VDEC, SRAM, router, sync manager, HIF, AXUSER, QMAN, ARC AUX/DCCM, HBW/LBW, CGM, and special/debug windows.
- Correct interpretation depends on other generated register headers that define register offsets inside these base windows, and on driver code that maps these physical/MMIO addresses into accessible regions.
- Because this is generated, the authoritative source is likely outside the repository or outside this header; manual edits would be fragile and should be avoided.

## Risks and Invariants

- The chunk starts and ends mid-family. `DCORE0_RTR2` is missing its earlier base/status entries from this chunk, and `DCORE1_SRAM0` is missing the remainder of its debug-counter entries. Any per-family analysis must merge adjacent chunks before claiming completeness.
- Macro triplets are only conventionally paired. A typo in one macro name can silently create an unmatched constant while leaving the compiler satisfied if no consumer references the missing spelling.
- The visible `DCORE1_TPC0`-`DCORE1_TPC5` blocks repeat `DCORE1_TPC*_QM_SPECIAL_SECTION` immediately after `DCORE1_TPC*_CFG_KERNEL_TENSOR_0_MAX_OFFSET`, where the surrounding pattern would suggest a `DCORE1_TPC*_CFG_KERNEL_TENSOR_0_SECTION` name. This same duplicate-section pattern also appears earlier for `DCORE0_TPC*`, so it may be generator behavior, but it is a visible maintenance risk for any consumer expecting full `BASE`/`MAX_OFFSET`/`SECTION` triplets for tensor 0.
- Numeric literals use `ull`. Consumers storing these in narrower integer types risk truncation, especially as addresses move above 32-bit ranges in later hardware generations.
- Repeated families are easy to process incorrectly with ad hoc string matching. For example, `MME` contains deeply nested names such as `CTRL_LO_ARCH_AGU_*`, while router and master-interface blocks use shorter repeated names.
- `MAX_OFFSET` and `SECTION` are not always equal and should not be treated as interchangeable. Some windows have a small local `MAX_OFFSET` but a much larger `SECTION`, while others have wide debug or object ranges.
- Duplicate macro names in generated headers can be benign if values match, but they still hide missing expected macros and may defeat tools that assume one define per logical register-map item.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to complete the beginning of `DCORE0_RTR2`, including its base router and transaction-stat definitions before line 8834.
- The following chunk is needed to complete `DCORE1_SRAM0` and likely the remaining `DCORE1_SRAM` instances and later DCORE address-map families.
- Driver call sites that consume these macros are outside this header. This chunk does not show how `BASE`, `MAX_OFFSET`, or `SECTION` are used for MMIO reads/writes, debugfs dumps, reset sequencing, or error reporting.
- Other generated headers are needed to map offsets within these base windows to concrete register names and bitfields.
- The generator source or hardware register database is not visible here, so repeated anomalies such as the TPC tensor-0 section-name omission cannot be classified as intended ABI, generator quirk, or bug from this chunk alone.


### chunk_246dc66af4b7_0004 lines 13503-18088

# Chunk Research: chunk_246dc66af4b7_0004

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`

Line range: 13503-18088

## Scope

This chunk is a generated-style Gaudi2 ASIC register block map expressed entirely as C preprocessor macros. It defines base addresses, maximum offsets, and section sizes for a contiguous portion of the Linux driver register aperture. The range starts in the middle of the `DCORE1_SRAM0_DBG_CNT_*` table and ends in the middle of the `DCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR*` table, so both boundaries depend on neighboring chunks for complete per-block coverage.

The public surface in this chunk is the macro namespace itself. Macros with `mm..._BASE` names expose 64-bit MMIO base addresses using `ull` constants. Matching non-`mm` macros expose `_MAX_OFFSET` and `_SECTION` constants. Downstream driver code can combine these constants with generated register offsets, range iterators, block allowlists, debug dumps, reset logic, address decoders, or protection/firewall tables.

## Visible Register Block Coverage

The chunk covers the tail of DCORE1 SRAM0 debug counters, then DCORE1 SRAM1-SRAM7, EDMA0-EDMA1, decoder/video-decoder blocks, and a large DCORE2 region:

| Lines | Visible prefix | Notes |
| --- | --- | --- |
| 13503-13948 | `DCORE1_SRAM0` through `DCORE1_SRAM7` | SRAM bank, router, debug counter, low-level-stat counter, and special ranges. SRAM0 is partial at the start. |
| 13951-14200 | `DCORE1_EDMA0`, `DCORE1_EDMA1` | EDMA queue manager, ARC, WR64 base-address windows, AXUSER, debug, CGM, and master-interface ranges. |
| 14203-14338 | `DCORE1_DEC0`, `DCORE1_VDEC0`, `DCORE1_DEC1`, `DCORE1_VDEC1` | Decoder command/L2C and video decoder bridge/control/master-interface ranges. |
| 14341-15706 | `DCORE2_TPC0` through `DCORE2_TPC5` | TPC queue-manager/config/master-interface blocks, including kernel and QM tensor windows 0-15, sync-object windows, AXUSER, debug, CGM, and WR64 base-address windows. |
| 15709-15910 | `DCORE2_HMMU0` through `DCORE2_HMMU3` | HMMU MMU, STLB, scramble output, and master-interface ranges. |
| 15913-16624 | `DCORE2_MME_*` | Large MME map: QM ARC/DCCM/AUX/dup/acp engines, MME queue manager, low/high control windows, shadow register sets, EU BIST, SBTE0-3, ACC, writeback, and master-interface windows. |
| 16627-16666 | `DCORE2_SYNC_MNGR_*` | Sync manager object range, global range, and master-interface ranges. |
| 16669-16690 | `DCORE2_HIF0` through `DCORE2_HIF3` | HIF base and special ranges. |
| 16693-17554 | `DCORE2_RTR0` through `DCORE2_RTR7` | Router control, H3, master-interface, address decoder, low-level stat, MFIFO, transaction stat, special, and debug-address ranges. |
| 17557-18034 | `DCORE2_SRAM0` through `DCORE2_SRAM7` | SRAM bank/router/debug-counter and low-level-stat-counter ranges. |
| 18037-18088 | `DCORE2_EDMA0` | Begins EDMA0 QM block and reaches WR64 base address 13; the EDMA0 block is incomplete in this chunk. |

## Macro API Shape

Most register subregions follow this triplet pattern:

```c
#define mm<block>_<subregion>_BASE <absolute-address>ull
#define <block>_<subregion>_MAX_OFFSET <window-limit>
#define <block>_<subregion>_SECTION <section-span>
```

The `mm` prefix is applied only to base address constants. The `MAX_OFFSET` and `SECTION` constants use the same logical block/subregion name without the `mm` prefix. This convention is consistent across DCORE1 SRAM/EDMA/VDEC, DCORE2 TPC/HMMU/MME/router/SRAM/EDMA blocks visible here.

Common subregion patterns include:

- `*_SPECIAL`: special register windows, commonly based at offsets ending in `E80`, often with `MAX_OFFSET 0x1800`.
- `*_MSTR_IF_*`: master-interface windows split by shared/private, HBW/LBW, E2E credit, AXUSER, debug, and core HBW/LBW paths.
- `*_QMAN_WR64_BASE_ADDR0` through `*_QMAN_WR64_BASE_ADDR15`: queue-manager 64-bit write base-address windows, spaced by 8 bytes.
- `*_CFG_KERNEL_TENSOR_0` through `*_CFG_KERNEL_TENSOR_15` and `*_CFG_QM_TENSOR_0` through `*_CFG_QM_TENSOR_15`: TPC tensor configuration windows.
- `*_DBG_CNT_*` and `*_LL_STAT*`: debug counter and low-level-stat counter ranges for HBW/LBW read/write request/response traffic.

## Control Flow

There is no executable control flow in this chunk. The only compile-time behavior is macro substitution by the C preprocessor. Runtime effects are indirect: code elsewhere may use these constants to calculate MMIO addresses, validate register offsets, iterate address ranges, or configure access permissions. Any ordering or sequencing semantics are therefore imposed by consumers outside this chunk, not by the header itself.

The address layout is nevertheless highly structured. DCORE1 SRAM instances progress in regular `0x8000` address steps. DCORE2 TPC instances progress in regular `0x10000` address steps from `0x4400000` through `0x445CE80`. DCORE2 HMMUs use `0x10000` spacing. DCORE2 routers use `0x8000` spacing. DCORE2 SRAM instances use `0x8000` spacing. These repeated strides are useful for generated consumers, but this chunk exposes each instance as a separate macro rather than as a computed formula.

## State Model

The state represented here is static hardware address-map state, not mutable C data. Each macro encodes one of:

- An absolute MMIO base address for a hardware block or sub-block.
- A maximum offset used to bound accesses relative to that block.
- A section size used to describe the span of a block in a larger aperture or table.

The values imply hardware-visible state groups: queue-manager DCCM/ARC state, TPC kernel/QM tensor descriptors and sync objects, MME shadow/control state, router transaction/stat counters, HMMU/STLB state, sync manager objects, HIF ranges, and SRAM debug/stat counters. Mutability and synchronization are governed by the hardware and by driver code that reads or writes these addresses.

## Dependencies

This chunk depends on the surrounding generated header contract:

- The macro naming scheme must match generated register definitions and driver consumers that expect `mm..._BASE`, `_MAX_OFFSET`, and `_SECTION` names.
- Consumers must include this header before using the constants; no local includes or type definitions are visible in this chunk.
- The `ull` suffix assumes consumers treat base addresses as unsigned 64-bit-capable constants.
- The constants must agree with other Gaudi2 ASIC register headers, address decoder logic, firmware-facing tables, debugfs/reg-dump code, and any allowlist/protection logic that uses block sections.

No functions, structs, enums, or local helper macros are defined in this range.

## Risks and Anomalies

- The chunk begins with `DCORE1_SRAM0_DBG_CNT_L_LBW_DBG_CNT_SECTION` at line 13503, while the corresponding `mm...BASE` and `_MAX_OFFSET` for that specific subregion are outside this chunk. A merged report must recover that context from the previous chunk.
- The chunk ends at `mmDCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR13_BASE` on line 18088 without the matching `_MAX_OFFSET` and `_SECTION`, and without the rest of EDMA0. A merged report must recover that context from the next chunk.
- Six duplicate macro definitions are visible for `DCORE2_TPC{0..5}_QM_SPECIAL_SECTION`. In each case the value is repeated as `0x1800` immediately after `*_CFG_KERNEL_TENSOR_0_MAX_OFFSET`, while an earlier definition already follows `*_QM_SPECIAL_MAX_OFFSET`. Because the value is identical, this is likely a generator artifact rather than a functional conflict, but duplicate macro definitions can still trigger compiler warnings if warning policy changes.
- The file relies on thousands of hand-unfriendly numeric constants. Any single wrong generated address, offset, suffix, or instance number would compile cleanly but misdirect MMIO accesses.
- Several logical windows intentionally overlap or share base addresses, such as TPC `CFG_KERNEL_TENSOR_0_BASE` and `CFG_BASE` both starting at the same address for each TPC. Consumers must understand whether a macro names a broad block, a nested subwindow, or an alias.
- Some section sizes are much larger than the nearby max offsets, and some are unusual (`0x13180`, `0x23180`, `0xA180`, `0xB180`, `0x1E000`). These may be correct aperture spans, but range-checking code must use the intended field, not infer size from adjacent address deltas.

## Unresolved Cross-Chunk References

- Complete `DCORE1_SRAM0` coverage requires the preceding chunk because this range starts after several SRAM0 debug-counter definitions.
- Complete `DCORE2_EDMA0` coverage requires the following chunk because this range stops inside the WR64 base-address table.
- Whole-file consumers may group these macros with definitions before and after this range for other DCORE0/DCORE1/DCORE2/DCORE3 blocks; the repeated patterns here should be reconciled with those neighboring chunks before drawing conclusions about global topology.
- The generation source for this header is not visible in this chunk. Any durable fix for duplicate or suspicious values should likely be made in the generator or upstream register database, not by editing only this generated header.


### chunk_dac229f131af_0005 lines 18089-22768

# Chunk Research: chunk_dac229f131af_0005

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 18089-22768

## Scope

This chunk is a middle slice of the auto-generated Gaudi2 block-address header. The file header says it is auto-generated and should not be edited manually. The requested range contains only preprocessor `#define` constants; there are no C types, functions, declarations, inline helpers, conditionals, or executable statements in this chunk.

The visible constants describe memory-mapped hardware block windows by repeating a three-macro pattern:

- `mm<block>_BASE`: 64-bit base address literal with `ull` suffix.
- `<block>_MAX_OFFSET`: maximum offset accepted within that block window.
- `<block>_SECTION`: section/span value used by generated register access metadata.

The chunk starts inside the `DCORE2_EDMA0` block. Line 18089 contains `DCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR13_MAX_OFFSET`, while the matching `mmDCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR13_BASE` is immediately before the chunk at line 18088. The chunk ends inside the `PSOC_ARC0_MSTR_IF` block at `mmPSOC_ARC0_MSTR_IF_DBG_HBW_BASE`; the corresponding `MAX_OFFSET` and `SECTION` macros are after the chunk.

## APIs And Data Defined

This header exposes compile-time register block address constants to the Gaudi2 driver through `gaudi2_regs.h`, which includes `gaudi2_blocks_linux_driver.h`. These macros are the API: downstream code uses them as constants for CPU/QMAN DCCM mapping, security protection-block lists, and register block calculations.

The requested range contains 1,560 visible `mm..._BASE` macros, plus matching `MAX_OFFSET` and `SECTION` macros for all complete triples. Visible base addresses run from `0x45CA970ull` through `0x4C5AB00ull`.

Major visible block families:

- `DCORE2`: tail of `EDMA0`, full `EDMA1`, decoder/video decoder windows for `DEC0`, `VDEC0`, `DEC1`, and `VDEC1`.
- `DCORE3`: `TPC0` through `TPC5`, `HMMU0` through `HMMU3`, a large `MME` region, sync manager, `HIF0` through `HIF3`, routers `RTR0` through `RTR7`, SRAM banks `SRAM0` through `SRAM7`, `EDMA0`, `EDMA1`, and decoder/video decoder windows.
- Top-level system blocks: `GIC`, PCIe wrapper/DBI/core/AUX/PHY/MSI/ELBI/MSTR/LBW/MSIX windows, and the beginning of PSOC peripheral and ARC0 windows.

Repeated sub-block patterns are significant:

- QMAN-related blocks expose `QM_DCCM`, `QM_ARC_AUX`, `QM`, `QM_QMAN_WR64_BASE_ADDR0..15`, secured/non-secured AXUSER, debug, CGM, and special windows for EDMA and TPC units.
- TPC configuration blocks expose `CFG_KERNEL_TENSOR_0..15`, `CFG_QM_TENSOR_0..15`, kernel/QM sync object, AXUSER, and special windows.
- Router and MSTR_IF blocks expose shared/private HBW/LBW request routing, end-to-end credit, AXUSER, debug HBW/LBW, core HBW/LBW, and special windows.
- SRAM blocks expose bank, router, and debug counter windows, including HBW/LBW request/response counter windows.

## Control Flow

There is no local control flow. All behavior is indirect through macro expansion in other driver translation units.

Observed consumers include:

- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`, which includes this header as part of the Gaudi2 register-definition umbrella.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`, where `mmDCORE3_TPC0_QM_DCCM_BASE` and neighboring TPC/EDMA QMAN DCCM constants populate CPU ID to DCCM base mappings.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_security.c`, where PSOC and PCIe block base macros from this chunk are placed into protection-block arrays such as `gaudi2_pb_psoc` and `gaudi2_pb_pcie`.

Runtime control flow therefore happens in the consumers: driver initialization, security setup, register access, and hardware block mapping code selects these macro values at compile time and uses them as addresses. This chunk itself cannot branch, validate, or recover from incorrect values.

## State And Data Effects

The chunk defines no mutable state. It does not allocate storage, emit symbols, register callbacks, or perform I/O.

The constants affect driver state indirectly wherever they are used to:

- build CPU/QMAN ARC DCCM address tables;
- enumerate protected hardware blocks;
- compute base-plus-offset register addresses;
- constrain register windows using `MAX_OFFSET` or `SECTION` metadata;
- identify debug, AXUSER, special, SRAM, PCIe, PSOC, decoder, DMA, TPC, MME, router, and sync-manager block regions.

Correct operation depends on the generated triples staying aligned. For a given block, `mm..._BASE`, `..._MAX_OFFSET`, and `..._SECTION` describe one logical address window; consumers may assume that naming and values are coherent without runtime checking.

## Dependencies

The chunk depends on C preprocessor macro semantics only. It has no local includes, typedefs, structs, enums, or function dependencies.

External dependency relationships visible from the repository:

- `gaudi2_regs.h` is the aggregation point that makes these block macros available alongside register-specific headers.
- Gaudi2 driver code depends on these names matching the generated ASIC register naming scheme. Examples from this range include `mmDCORE2_EDMA1_QM_DCCM_BASE`, `mmDCORE3_TPC0_QM_DCCM_BASE`, `mmPCIE_WRAP_BASE`, and `mmPSOC_ARC0_CFG_BASE`.
- Security code depends on top-level block base macros for protection-block lists; if a base macro is wrong or missing, the wrong block may be secured or left unsecured.
- CPU mapping code depends on DCORE/TPC/EDMA QMAN DCCM base constants preserving the hardware ordering implied by CPU IDs.

## Risks And Invariants

- The file is auto-generated. Manual edits risk drifting from the hardware register database and from sibling generated register headers.
- Chunk boundaries split logical triples: the first visible lines lack their matching `BASE` macro inside the chunk, and the last visible `BASE` macro lacks its `MAX_OFFSET` and `SECTION` inside the chunk.
- The macro namespace is flat. A duplicate or renamed macro can silently change compile-time address selection or cause broad build failures.
- Many block families are repetitive with fixed strides. A single shifted address, copied section value, or off-by-one tensor/QMAN index can misdirect register access while still compiling cleanly.
- Address literals use 64-bit `ull` suffixes. Reformatting tools or generators must preserve unsigned width so large addresses remain type-safe on all supported build targets.
- Security-sensitive arrays consume some of these values. Incorrect PSOC or PCIe block bases can weaken protection-block configuration or block legitimate register access.
- The `MAX_OFFSET` and `SECTION` values are not uniformly identical; for example, some special, debug, AXUSER, and QMAN WR64 entries use different spans. Consumers must not infer all block sizes from family name alone.

## Unresolved Cross-Chunk References

- The beginning of `DCORE2_EDMA0` is before this range, including the `BASE` macro for `QMAN_WR64_BASE_ADDR13`.
- The completion of `PSOC_ARC0_MSTR_IF_DBG_HBW` and later PSOC ARC0/ARC1/JT/SMI blocks is after this range.
- The generator or source register database that produced this header is not visible in this chunk.
- Most direct consumers of the macros are outside this range; this chunk shows constants but not the register access helpers, security programming logic, or initialization paths that use them.
- Sibling generated headers included by `gaudi2_regs.h` define register offsets inside these blocks and must be consulted to verify base-plus-offset use.


### chunk_b18f0dc1a7fd_0006 lines 22769-27901

# Chunk Research: chunk_b18f0dc1a7fd_0006

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 22769-27901

## Scope

This chunk is a middle slice of the generated Gaudi2 Linux-driver block register map header. It contains only preprocessor constants: 5,133 `#define` lines arranged as 1,711 register-block triplets. Each complete triplet has a `mm..._BASE` 64-bit physical/MMIO base address, a matching `..._MAX_OFFSET`, and a matching `..._SECTION`.

The requested range is not syntactically aligned with the register triplet structure. It starts after `mmPSOC_ARC0_MSTR_IF_DBG_HBW_BASE` was defined at line 22768, so lines 22769-22770 contain only that block's trailing max-offset and section constants. It ends at line 27901 with `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE`; that block's `MAX_OFFSET` and `SECTION` constants are in the following chunk.

## APIs And Data Defined

- The chunk defines macro constants for MMIO/register aperture discovery. These are compile-time APIs consumed by driver code or generated register access helpers; there are no C functions, structs, enums, or variables here.
- Macro naming follows the surrounding header convention:
  - `mm<block>_BASE` is an unsigned long long base literal, for example `mmPDMA0_QM_BASE 0x4C8A000ull`.
  - `<block>_MAX_OFFSET` describes the highest register offset span for that block.
  - `<block>_SECTION` describes the section/window size used by the generated address map.
- Major block families visible in this range include:
  - PSOC/JT/SMI/I2C/SVID control and master-interface windows from approximately `0x4C5AB00` through `0x4C7FE80`.
  - PDMA0 and PDMA1 queue-manager, ARC auxiliary/DCCM, DMA core, AXUSER, debug, CGM, special, and master-interface windows from `0x4C80000` through `0x4C9CE80`.
  - CPU CA53, CPU interface, timestamp, and CPU master-interface windows around `0x4CC0000`.
  - PMMU HBW/LBW/STLB and PMMU PLL windows around `0x4D00000`.
  - XBAR mid/edge windows and DCORE0-DCORE3 XBAR PLL/TS wrapper windows through the `0x4D4...` to `0x4F7...` ranges.
  - PCIe PMA windows `PCIE_PMA_0` through `PCIE_PMA_3`.
  - ROT0/ROT1 queue-manager and master-interface windows.
  - SFT0-SFT3 HBW/LBW router-interface windows, each with router control, debug, clock-gate, and AXUSER aperture constants.
  - ARC farm, scheduler, duplication, L2 cache, FAR, HBM, and master-interface windows around `0x4E81000` through `0x4EDE80`.
  - HBM0-HBM5 memory-controller, BIST, register-memory, special, and PHY windows from `0x5000000` through `0x52C0000`.
  - NIC0 user-mode-region, queue-manager, QPC, transport, MAC, PRT0, and NIC1 UMR/QM/QPC windows from `0x5400000` through the chunk-ending `0x54A0000`.

## Control Flow

There is no executable control flow in this chunk. All behavior is indirect: driver code that includes this header can select these macros while configuring register windows, issuing MMIO reads/writes, building debug dumps, validating address ranges, or mapping block-specific apertures.

The only "flow" visible in the data is the generated address-map ordering. Blocks are laid out in ascending address order, with repeated templates for master interfaces (`RR_SHRD_HBW`, `RR_PRVT_HBW`, `RR_SHRD_LBW`, `RR_PRVT_LBW`, `E2E_CRDT`, `AXUSER`, `DBG_HBW`, `DBG_LBW`, `CORE_HBW`, `CORE_LBW`, `SPECIAL`), queue managers (`QMAN_WR64_BASE_ADDR0..15`, AXUSER secured/nonsecured, debug, CGM, special), NIC UMR instances, and HBM channels.

## State And Data Effects

- The chunk has no runtime state and performs no reads, writes, locking, allocation, or error handling.
- Its constants affect runtime only when other code expands them into address arithmetic or register access calls.
- Correctness depends on each triplet remaining internally aligned: the macro stem before `_BASE`, `_MAX_OFFSET`, and `_SECTION` must identify the same hardware block.
- Several sections are intentionally larger than the adjacent max offset or continue into a special window; consumers should not infer simple contiguity solely from adjacent lines.

## Dependencies

- This chunk depends on the surrounding header context for include guards and for earlier/later pieces of split triplets. The visible lines alone are not a standalone C header fragment.
- Consumers depend on the `mm` prefix and `_BASE`/`_MAX_OFFSET`/`_SECTION` suffix conventions used throughout the Habanalabs Gaudi2 register headers.
- The literals use the `ull` suffix, so downstream code should treat base addresses as 64-bit-capable constants.
- Hardware meaning is external to this chunk: the register apertures correspond to Gaudi2 PSOC, PDMA, CPU, PMMU, DCORE/XBAR, PCIe, ROT, SFT, ARC, HBM, NIC, MAC, and PRT blocks. Detailed register fields are not present here.

## Risks And Invariants

- Boundary risk: line 22769 belongs to a register triplet whose base macro is just before the chunk, and line 27901 starts a register triplet whose max-offset and section are just after the chunk. Any chunk-local parser must handle incomplete edge records.
- Generated-map integrity is the main invariant. A single changed address, suffix, macro stem, or ordering point can mis-map MMIO accesses to the wrong hardware aperture.
- Repeated templates make copy/paste or generator drift hard to spot manually, especially in PDMA0/PDMA1, DCORE0-DCORE3, HBM0-HBM5, and NIC0/NIC1 blocks.
- Some block counts are large and patterned: the chunk includes 415 NIC0 base macros and 144 NIC1 base macros, plus repeated UMR doorbell/completion-queue definitions. Off-by-one instance generation would be easy to miss by visual review.
- The constants encode security-relevant apertures such as `AXUSER_SECURED`, `AXUSER_NONSECURED`, privileged doorbells, and PSOC security blocks. Incorrect definitions could route accesses with the wrong privilege/security attributes.
- `MAX_OFFSET` and `SECTION` values are not uniform; examples include `0x1000`, `0x1800`, `0x40000`, `0x140000`, and larger section spans such as HBM/NIC composite windows. Consumers should not hard-code a single window size.

## Unresolved Cross-Chunk References

- `mmPSOC_ARC0_MSTR_IF_DBG_HBW_BASE` is defined on line 22768, immediately before this chunk; only its `MAX_OFFSET` and `SECTION` constants are visible here.
- `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE` appears at line 27901, but its `MAX_OFFSET` and `SECTION` constants begin at lines 27902-27903 in the next chunk.
- NIC1 UMR1 definitions continue after this range, so this chunk does not cover the complete NIC1 address map.
- The include guard, file-level generation comments, and any consumers of these macros are outside this range.
- Field-level register definitions, accessors, and validation tests for these base windows are not visible in this chunk.


### chunk_ce23eac4ec43_0007 lines 27902-32833

# Chunk Research: chunk_ce23eac4ec43_0007

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 27902-32833

## Scope

This chunk is a generated-style register block map for Gaudi2 NIC-related Linux-driver access windows. It contains only preprocessor `#define` constants; there are no C functions, structs, inline helpers, conditional branches, or runtime statements in the visible range.

The visible span starts inside the `NIC1_UMR1_0_UNSECURE_DOORBELL0` triplet, then covers the tail of NIC1, all of NIC2 through NIC4, and the beginning of NIC5. Each register-window symbol usually appears as a triplet:

- `mm..._BASE`: absolute MMIO base address, emitted as an unsigned long long literal.
- `..._MAX_OFFSET`: upper offset bound for the window.
- `..._SECTION`: section size or aperture classification value used by consumers of this generated map.

The chunk boundaries are not semantic block boundaries. Line 27902 lacks the matching `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE` from the previous chunk, and line 32833 contains only the base define for `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR`; its max-offset and section defines continue after this chunk.

## APIs

The exported API surface is the set of macro names available to driver code, firmware tooling, generated register validators, and debug utilities that include this header. The macros in this range are numeric constants, not callable APIs.

Major visible families:

- `NIC1_UMR1`, lines 27902-28125: UMR1 lane windows for NIC1 instances 0 through 14. Each instance exposes unsecure doorbells 0/1, completion queue CI windows 0/1, and a `SPECIAL` region. The first triplet is partial because its base define is before line 27902.
- `NIC1_QM`, `NIC1_QM1`, and `NIC1_QPC1`, lines 28126-28329: queue manager DCCM/ARC AUX windows, QMAN WR64 base-address registers 0 through 15, AXUSER, debug, CGM, special windows, then QPC DBFIFO CI update addresses 0 through 29 plus secure/privileged DBFIFO and AXUSER request/response windows.
- `NIC1_TMR`, `RXB`, `RXE0`, `RXE1`, `TXS`, `TXE`, `TXB`, `MSTR_IF`, `TX_AXUSER`, `SERDES`, `PHY`, `PRT1_MAC`, and `NIC1_MAC`, lines 28330-28728: timer, receive/transmit, master interface, physical/SerDes, port MAC AUX/core, RS-FEC, global stats, and per-channel MAC PCS/128/AN register windows.
- `NIC2`, lines 28729-29985; `NIC3`, lines 29986-31242; and `NIC4`, lines 31243-32499: complete repeated NIC blocks. Each includes UMR0, QM0/QPC0, UMR1, QM1/QPC1, TMR, RX/TX, master interface, SerDes/PHY, port MAC, and NIC MAC register windows.
- `NIC5`, lines 32500-32833: start of NIC5. This chunk covers UMR0 instances 0 through 14, QM DCCM0/ARC AUX0/QM0, and the start of QPC0 through `DBFIFO9_CI_UPD_ADDR_BASE`.

The address bands visible here progress by NIC group: NIC1 values are around `0x54A0000` through `0x54EAxxx`, NIC2 around `0x5500000` through `0x556Axxx`, NIC3 around `0x5580000` through `0x55EAxxx`, NIC4 around `0x5600000` through `0x566Axxx`, and NIC5 begins around `0x5680000`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the generated ordering of macro definitions:

1. A partial `NIC1_UMR1_0_UNSECURE_DOORBELL0` window continues from the previous chunk.
2. NIC1 completes UMR1 instance windows, then queue-manager, QPC, timer, RX/TX, master, PHY, port MAC, and MAC stats/channel windows.
3. NIC2, NIC3, and NIC4 repeat a full two-queue block pattern: UMR0/QM0/QPC0, UMR1/QM1/QPC1, then common TMR/RX/TX/MSTR/PHY/MAC families.
4. NIC5 begins with UMR0 and QM0/QPC0, but QPC0 continues into the next chunk.

Consumers are expected to select a macro by block name and register window, then combine the base with register offsets elsewhere. Any actual bounds checking, address translation, MMIO read/write sequencing, or security policy is outside this header chunk.

## State

This chunk defines compile-time constants only. It introduces no mutable global state, no local variables, no locks, no memory allocation, and no side effects.

The meaningful state encoded by the constants is hardware address-map metadata:

- Absolute base addresses for register windows.
- Maximum allowed offsets for those windows.
- Section or aperture sizing/classification values.
- Repeated instance indices for UMR and DBFIFO/CQ windows.
- Channel indices for MAC and RXE completion-queue AXUSER windows.

The repeated patterns imply hardware topology state: NIC2 through NIC4 have both UMR/QM/QPC pairings 0 and 1 in this range, while NIC5 only has the beginning of UMR0/QM0/QPC0 here. NIC1's UMR0/QM0/QPC0 content is mostly before this chunk, while UMR1/QM1/QPC1 content is visible here.

## Dependencies

Direct dependencies are minimal because these are self-contained macro constants. The important dependencies are consumers and adjacent generated definitions:

- Code including `gaudi2_blocks_linux_driver.h` depends on these exact macro names and numeric values for Gaudi2 register access.
- Register accessors elsewhere likely pair these `_BASE`, `_MAX_OFFSET`, and `_SECTION` values with per-register offsets from other ASIC register headers.
- Tooling or scripts that parse `mm*` prefixes may depend on the convention that base-address macros start with `mm`, while max-offset and section macros do not.
- The adjacent previous chunk is required to complete the first visible register-window triplet.
- The adjacent next chunk is required to complete the final visible `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR` triplet and the rest of NIC5.

There are no visible `#include` directives or type dependencies in this line range.

## Risks And Edge Cases

- The chunk begins and ends in the middle of logical register-window triplets. Any automated parser that assumes every visible block has exactly three defines will mis-handle `NIC1_UMR1_0_UNSECURE_DOORBELL0` and `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR` unless it merges adjacent chunks.
- The file appears generated and highly repetitive. Manual edits risk subtle address-map corruption, especially because adjacent NIC blocks are similar but not identical in base addresses, section values, and queue indices.
- Some final instance or special windows have shorter section values than the common pattern, such as `NIC1_UMR1_14_SPECIAL_SECTION 0x1180` and `NIC5_QM0_QMAN_WR64_BASE_ADDR15_SECTION 0x1880`. Consumers should not infer all repeated entries share one uniform section value.
- Prefix-count overlap can be misleading: `NIC*_RXE0` and `NIC*_RXE1` base/special windows interleave with many `RXE*_AXUSER_AXUSER_CQ*` windows. A parser that groups by only the first two underscore fields may report overlapping ranges even though each macro name is distinct.
- These constants encode MMIO/security-sensitive regions such as unsecure doorbells, secured/nonsecured AXUSER windows, privileged DBFIFO, and debug HBW/LBW windows. Wrong values can expose incorrect apertures or direct accesses to the wrong hardware block.
- Numeric literals use the `ull` suffix for bases, while offsets and sections are unsuffixed hex constants. Consumers should preserve integer widths where addresses exceed 32-bit assumptions in other contexts, even though these visible addresses still fit below 4 GiB.

## Unresolved Cross-Chunk References

- Previous chunk: must document the end of `NIC1_QPC0` and the missing `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE` at line 27901.
- Next chunk: must document `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR_MAX_OFFSET`, `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR_SECTION`, later `NIC5_QPC0_DBFIFO*` entries, and the remainder of NIC5.
- Whole-file context: earlier and later chunks are needed to confirm whether this header has include guards, generation provenance comments, companion macro naming rules, and complete NIC0/NIC5+ coverage.
- Consumer context: this chunk does not show the code that validates `_MAX_OFFSET`, interprets `_SECTION`, or maps `mm..._BASE` constants into kernel MMIO operations.


### chunk_26f587102536_0008 lines 32834-37759

# Chunk Research: chunk_26f587102536_0008

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`  
Line range: 32834-37759

## Scope

This chunk is part of an auto-generated Gaudi2 ASIC register-block header. It contains preprocessor constants only: no C functions, types, enums, inline helpers, conditionals, or runtime code are introduced in this line range.

The visible macros describe MMIO aperture metadata for Gaudi2 NIC and port blocks. Each logical block normally appears as a three-macro record:

- `mm<block>_BASE`: 64-bit base address literal with `ull` suffix.
- `<block>_MAX_OFFSET`: maximum offset used by the block/register-window tooling.
- `<block>_SECTION`: section/window span used by the generated register map.

The chunk starts in the middle of the `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR` record and ends in the middle of the `NIC9_QM_ARC_AUX0_SPECIAL` record, so those two records are incomplete inside this chunk.

## APIs And Data Contract

The public surface is the macro namespace exported by this header. Consumers can include the file and refer directly to symbolic address constants such as `mmNIC5_QPC1_BASE`, `NIC6_RXE0_AXUSER_AXUSER_CQ31_BASE`, `mmNIC8_MAC_CH3_MAC_AN_BASE`, or `NIC9_UMR0_14_SPECIAL_SECTION`.

Visible block families:

- `NIC5`: continuation of `QPC0`, complete `UMR1`, `QM_DCCM1`, `QM_ARC_AUX1`, `QM1`, `QPC1`, `TMR`, `RXB_CORE`, `RXE0/1`, `TXS0/1`, `TXE0/1`, `TXB`, `MSTR_IF`, `TX_AXUSER`, `SERDES0/1`, `PHY`, and `MAC` ranges.
- `PRT5`: MAC auxiliary/core ranges associated with NIC5.
- `NIC6`: complete `UMR0`, `QM_DCCM0`, `QM_ARC_AUX0`, `QM0`, `QPC0`, `UMR1`, `QM_DCCM1`, `QM_ARC_AUX1`, `QM1`, `QPC1`, timer, RX, TX, master-interface, SERDES, PHY, and MAC ranges.
- `PRT6`: MAC auxiliary/core ranges associated with NIC6.
- `NIC7`: complete analog of the NIC6 pattern, including `UMR0`, `QM0`, `QPC0`, `UMR1`, `QM1`, RX/TX, master-interface, SERDES, PHY, MAC, and `PRT7` MAC ranges.
- `NIC8`: complete analog of the NIC6/NIC7 pattern, including `PRT8` MAC ranges.
- `NIC9`: start of the NIC9 map, covering `UMR0_0` through `UMR0_14`, `QM_DCCM0`, `QM_ARC_AUX0`, and the first macro of `QM_ARC_AUX0_SPECIAL`.

The generated naming contract is positional and mechanical. Prefixes encode the hardware instance (`NIC5` through `NIC9`, `PRT5` through `PRT8`), middle tokens encode sub-blocks (`UMR`, `QM`, `QPC`, `RXE`, `MSTR_IF`, `MAC`, and related units), and suffixes encode address metadata (`BASE`, `MAX_OFFSET`, `SECTION`). Many repeated arrays of resources use numeric suffixes, for example `UMR0_0` through `UMR0_14`, `QMAN_WR64_BASE_ADDR0` through `15`, `DBFIFO0` through `29`, and `AXUSER_CQ0` through `31`.

## Control Flow

There is no local control flow. The C preprocessor substitutes these constants at compile time wherever driver code includes this header.

Runtime control flow involving this chunk is indirect:

1. Driver code selects a Gaudi2 hardware block or register-window table entry.
2. The selected code uses one or more generated macros as fixed MMIO base, offset-limit, or section-span inputs.
3. Lower-level register access code computes concrete MMIO addresses or validates offsets against these constants.
4. Device access then occurs through the driver's broader MMIO/register APIs, not through logic in this header.

This chunk therefore contributes address-map state, not executable behavior.

## State And Semantics

All state is immutable compile-time register-map data. The values form a dense sequence of MMIO regions for NIC5 through the beginning of NIC9:

- NIC5 visible addresses run from the continued QPC0 doorbell FIFO area around `0x569F770ull` through MAC channel ranges ending around `0x56EF800ull`.
- NIC6 occupies the next visible NIC aperture from `0x5700000ull` through `0x576F800ull`.
- NIC7 occupies `0x5780000ull` through `0x57EF800ull`.
- NIC8 occupies `0x5800000ull` through `0x586F800ull`.
- NIC9 starts at `0x5880000ull` and is visible through `0x5898E80ull` in this chunk.

Important repeated semantics visible in the macro layout:

- `UMR0_*` and `UMR1_*` subinstances expose unsecure doorbell windows, completion queue consumer-index windows, and a `SPECIAL` window.
- `QM0` and `QM1` expose queue-manager base blocks, ARC auxiliary blocks, DCCM blocks, `QMAN_WR64_BASE_ADDR0..15`, AXUSER secure/non-secure windows, debug HBW/LBW windows, CGM, and special windows.
- `QPC0` and `QPC1` expose `DBFIFO*_CI_UPD_ADDR` windows for indices 0..29 plus secure/privileged variants, AXUSER windows for congestion queue, RX WQE, TX WQE/QMAN backpressure, DB FIFO, event queue/intr, error FIFO, QPC response/request, and special windows.
- RX blocks include `RXB_CORE`, `RXE0/1`, WQE ARUSER windows, and `RXE*_AXUSER_AXUSER_CQ0..31` completion-queue AXUSER windows.
- TX and master-interface blocks include scheduler/engine/buffer ranges, shared/private HBW/LBW round-robin ranges, end-to-end credit, AXUSER, debug, core HBW/LBW, and special windows.
- MAC-related blocks include PHY, port MAC AUX/core, RS-FEC, global stat control, RX/TX global stat lanes, RS-FEC stats, and four MAC channel PCS/128/AN windows.

The `MAX_OFFSET` and `SECTION` values are not uniform. Common values include `0x1000`, `0x1800`, `0x4000`, `0x5000`, `0x8000`, and larger MAC/channel spans such as `0x8C00`, `0xA400`, and `0x10800`. Some final entries in repeated subseries have shorter section values, for example QPC privileged DBFIFO sections and final UMR special sections, which suggests these constants encode exact generated window packing rather than a simple formula for all uses.

## Dependencies

Visible dependencies are minimal because this is a macro-only header:

- It depends on the include guard and file-level generated-header contract defined before this chunk.
- It depends on consumers treating `mm..._BASE` values as unsigned long long address constants.
- It depends on driver register/MMIO code elsewhere in the Habanalabs Gaudi2 driver to interpret `BASE`, `MAX_OFFSET`, and `SECTION` consistently.
- It depends on the hardware register-map generator that produced this file; there are no local comments explaining individual register meanings in this chunk.

Cross-file consumers are expected under the Gaudi2 ASIC driver and register access layers, but this chunk itself does not include headers, call functions, or declare C symbols.

## Risks And Edge Cases

- The file is explicitly auto-generated. Manual edits to any address, suffix, or section width would risk diverging from the hardware register map.
- The chunk boundary splits two three-macro records: line 32834 lacks the matching base macro inside the chunk, and line 37759 lacks matching max-offset and section macros inside the chunk.
- Repeated numeric series are easy to misuse if code assumes all instances are identical. Several visible final records have shortened `SECTION` values compared with earlier siblings.
- Address literals use `ull`; consumers that truncate to 32-bit types would corrupt every visible address.
- Macro names are long and similar. A typo between `QPC0` and `QPC1`, `UMR0` and `UMR1`, secure and non-secure AXUSER names, or `NIC7` and `NIC8` can still compile if it names a valid neighboring macro.
- The header provides constants but no range-checking helper. Correct enforcement of `MAX_OFFSET` and `SECTION` boundaries must happen in consuming code.

## Unresolved Cross-Chunk References

- The declaration context, include guard, generated-file warning, and earlier Gaudi2 block definitions are before this chunk.
- `NIC5_QPC0_DBFIFO9_CI_UPD_ADDR_BASE` is at line 32833, immediately before the requested range; this chunk starts with its `MAX_OFFSET` and `SECTION` macros.
- Earlier `NIC5_QPC0_DBFIFO0..8` entries and the start of the `NIC5_QPC0` record are in the previous chunk.
- `NIC9_QM_ARC_AUX0_SPECIAL_MAX_OFFSET` and `NIC9_QM_ARC_AUX0_SPECIAL_SECTION` are at lines 37760-37761, immediately after the requested range.
- The rest of `NIC9_QM0`, `QPC`, `UMR1`, RX/TX, PHY, MAC, and later NIC block maps continue after this chunk.
- The driver code that consumes these macros for MMIO access and register-window validation is outside this source slice.


### chunk_fa808fdc6ff9_0009 lines 37760-42845

# Chunk Research: chunk_fa808fdc6ff9_0009

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 37760-42845

## Scope

This chunk is a generated-style register block map for the Gaudi2 Linux driver. It contains 5,086 `#define` entries and no functions, structs, enums, conditionals, or executable control flow. The visible API surface is a set of preprocessor constants that name memory-mapped hardware blocks and describe each block with a base address, maximum offset, and section size.

## APIs And Exports

The chunk exports compile-time macros following a consistent naming contract:

- `mm<block>_BASE`: absolute MMIO base address as an unsigned long long literal, for example `mmNIC9_QM0_BASE 0x589A000ull` and `mmDCORE2_EDMA1_QM_ARC_RTT_BASE 0x65D9000ull`.
- `<block>_MAX_OFFSET`: maximum register offset or access span associated with the block.
- `<block>_SECTION`: generated section span used to describe the address-map interval before the next block or special window.

The exported macro families visible in this chunk include:

- NIC9 blocks from the tail of `NIC9_QM_ARC_AUX0` through `NIC9_QM0`, `NIC9_QPC0`, `NIC9_UMR1_*`, `NIC9_QM*`, `NIC9_QPC1`, `NIC9_TMR`, RX/TX blocks, master interface, SERDES, PHY, PRT9 MAC, and NIC9 MAC channel/stat/FEC blocks.
- Full NIC10 address-map coverage for `UMR0_*`, `QM*`, `QPC*`, `UMR1_*`, timer, RX/TX, master interface, SERDES, PHY, PRT10 MAC, and NIC10 MAC blocks.
- Full NIC11 address-map coverage for the same NIC10-style families, ending at NIC11 MAC channel auto-negotiation blocks.
- DCORE0 and DCORE1 debug/trace register coverage, including ROM table, four HMMUs, MME control/SBTE/ACC debug blocks, SM debug blocks, XFT/TFT/RTR/MIF funnels, EDMA0/1 debug blocks, and VDEC0/1 debug blocks.
- DCORE2 debug/trace register coverage from ROM table through HMMUs, MME, SM, funnels, EDMA0/1, VDEC0, and the first `DCORE2_VDEC1_CS_ROM_TBL` macros at the chunk end.

## Control Flow

There is no runtime control flow in this slice. Its effect is entirely through C preprocessing: including this header makes these numeric constants available to driver code that calculates MMIO addresses, validates offsets, builds block metadata tables, or emits debug/register dumps.

The ordering of definitions is nevertheless meaningful as data flow: the macros are laid out in ascending hardware address order. Consumers may rely on the naming and value consistency across NIC instances and DCORE instances rather than on any code-level sequencing inside this header.

## State Model

This chunk defines static hardware address-map state. It does not allocate or mutate software state.

Important state patterns visible here:

- NIC instances use repeated address windows. NIC9 starts in the `0x589A000` range, NIC10 in the `0x5900000` to `0x596F800` range, and NIC11 in the `0x5980000` to `0x59EF800` range.
- Queue manager and QPC blocks expose many per-doorbell or per-fifo address constants. For example `QMAN_WR64_BASE_ADDR0..15`, `DBFIFO0..29_CI_UPD_ADDR`, `DBFIFOSECUR_CI_UPD_ADDR`, and `DBFIFOPRIVIL_CI_UPD_ADDR`.
- UMR blocks repeat indexed subwindows `0..14`, each with unsecure doorbells, completion queue consumer indexes, and a special region.
- RXE blocks expose mirrored `RXE0` and `RXE1` macro sets, with base, CQ, IB, LBW/PKT/CFG AXUSER, EU, parser, WQ, WQE, and special AXUSER regions.
- DCORE debug blocks repeat across DCORE0, DCORE1, and DCORE2 with a fixed internal pattern: ROM table, HMMU debug fabric, MME debug fabric, SM debug fabric, funnel routers, EDMA debug, and VDEC debug.

## Dependencies

The chunk depends only on the C preprocessor and the larger generated header context. There are no local includes or type dependencies in the slice.

External consumers are expected elsewhere in the driver tree. Likely consumers are Gaudi2 register access, initialization, debug, and dump code that include this header and reference `mm..._BASE` constants or the companion `_MAX_OFFSET`/`_SECTION` macros. Because these are preprocessor symbols, the dependency contract is textual: renaming or removing any macro can break compile-time references outside this file.

## Risks

- Address-map correctness is hardware-critical. A wrong base address or section size can direct MMIO accesses to the wrong Gaudi2 block.
- The macro names are highly repetitive. Manual edits are risky because adjacent NIC or DCORE instances differ mostly by numeric instance id and address range.
- Some `_SECTION` values are much larger than the matching `_MAX_OFFSET`, such as NIC doorbell/update windows and MAC statistic subregions. This may be intentional generated spacing, but consumers must not assume `_SECTION == _MAX_OFFSET`.
- The chunk starts and ends mid-family. Any automated merge or review must preserve continuity with neighboring chunks to avoid dropping the leading `NIC9_QM_ARC_AUX0_SPECIAL_BASE` context or the remaining `DCORE2_VDEC1` definitions.
- The map contains security/privilege-sensitive names such as `SECUR`, `PRIVIL`, `SECURED`, and `NONSECURED`. Misusing these addresses in consumer code could cross intended access domains.

## Unresolved Cross-Chunk References

- The first visible lines are only `NIC9_QM_ARC_AUX0_SPECIAL_MAX_OFFSET` and `_SECTION`; the corresponding `mmNIC9_QM_ARC_AUX0_SPECIAL_BASE` and earlier `NIC9_QM_ARC_AUX0` definitions are in the previous chunk.
- NIC9 coverage in this slice does not include the beginning of NIC9; it begins after earlier NIC9 queue-manager ARC/DCCM/AUX definitions.
- The chunk ends after `DCORE2_VDEC1_CS_ROM_TBL_MAX_OFFSET` and before the corresponding `DCORE2_VDEC1_CS_ROM_TBL_SECTION` plus the rest of the DCORE2 VDEC1 block. The next chunk must complete that macro triplet.
- Whole-file consumers may expect the same generated pattern for DCORE3 and later hardware regions, but those are outside this slice.


### chunk_089ea478de10_0010 lines 42846-45067

# Chunk Research: chunk_089ea478de10_0010

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`  
Line range: 42846-45067

## Scope

This chunk is the final section of the Gaudi2 Linux-driver block-address header. It contains preprocessor constants for memory-mapped hardware debug and trace apertures, then closes the header guard at line 45067. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range starts in the middle of the `DCORE2_VDEC1` coresight/debug block and then covers the remaining generated-style address map:

- Tail of `DCORE2_VDEC1` from `DCORE2_VDEC1_CS_ROM_TBL_SECTION` through its BMON definitions.
- Full `DCORE3` debug/trace map: ROM table, HMMU0-3, MME control/SBTE/ACC blocks, SM, trace funnels, EDMA0-1, VDEC0-1, and XBAR-related entries.
- Global debug/trace blocks around CA53, PCI/PCIE, TOP, PSOC, PDMA0-1, XDMA, CPU, PMMU, ROT0-1, ARC farm, KDMA, and PCIE VDEC blocks.
- HBM0-HBM5 MC0/MC1 coresight blocks.
- NIC0-NIC11 debug blocks from `0x7300000` through `0x75F9000`.

The chunk has 2220 `#define` lines: 740 base-address constants, 740 max-offset constants, and 740 section-size constants. The counts are balanced only because the requested range begins with a `SECTION` define for a block whose `BASE` and `MAX_OFFSET` are in the previous chunk, while the final `NIC11_DBG_FUNNEL_NCH` block has only `BASE` and `MAX_OFFSET` before the file ends.

## APIs And Data Surface

The API surface is entirely macro-based. For each hardware aperture the header generally provides:

- `mm<block>_BASE`: an unsigned long long physical/register base address, using the `ull` suffix.
- `<block>_MAX_OFFSET`: the visible per-block register span, commonly `0x1000` and occasionally larger such as `0x1400` for ARC RTT blocks.
- `<block>_SECTION`: the reservation/alignment span for the block inside the larger address map.

Representative block families visible in this chunk include:

- Coresight component types: `CS_ROM_TBL`, `CS_DBG_ROM_TABLE`, `STM`, `CTI`, `ETF`, `SPMU`, `USER_CTI`, `BMON_CTI`, `BMON`, `ARC_RTT`, and `FUNNEL`.
- DCORE-local units: `DCORE3_HMMU*`, `DCORE3_MME_*`, `DCORE3_SM`, `DCORE3_EDMA*`, `DCORE3_VDEC*`, and `DCORE*_XBAR`.
- System-level units: `PCIE_*`, `PSOC_*`, `PDMA*`, `CPU_*`, `PMMU_*`, `ROT*`, `ARC_FARM_*`, `KDMA_*`, `HBM*_MC*`, and `NIC*_DBG_*`.

The constants are intended to be included by C sources that need fixed register block addresses. They do not create linkable symbols, storage, or runtime initialization.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior appears only through consumers that use these macros to build address tables or security ranges.

The visible consumer pattern is table-driven:

- `gaudi2_coresight.c` maps Gaudi2 coresight IDs to these `mm..._BASE` constants for STM, ETF, funnel, BMON, SPMU, and grouped per-engine debug descriptors.
- HMMU and engine coresight descriptors combine related constants from this chunk, for example `DCORE3_HMMU0` uses `mmDCORE3_HMMU0_CS_*` and `mmDCORE3_HMMU0_BMON_*`; `DCORE3_VDEC1` uses `mmDCORE3_VDEC1_CS_*` and `mmDCORE3_VDEC1_BMON_*`.
- NIC debug descriptors use the repeated two-slice NIC pattern: slice 0 at each NIC's first `0x?00000` aperture, slice 1 at the next `0x?20000` aperture, followed by TX and NCH funnels.
- `gaudi2_security.c` references at least `mmNIC11_DBG_FUNNEL_NCH_BASE + HL_BLOCK_SIZE` when defining low-bandwidth/security ranges, so the end of this chunk affects security aperture boundaries.

Any control-flow decisions about whether a block is enabled, secured, traced, or exposed are outside this header. This chunk supplies the numeric constants those decisions act on.

## State And Invariants

The state represented here is immutable hardware address-map data encoded as C preprocessor definitions.

Important invariants visible in the range:

- Most block definitions are arranged in triples: base, maximum offset, and section size.
- Addresses generally advance on `0x1000`, `0x8000`, `0x10000`, `0x20000`, or larger aperture boundaries depending on block family.
- Many coresight/debug blocks use a common component order: ROM table, STM, CTI, ETF, SPMU, user CTI, BMON CTI, BMON instances, ARC RTT, and funnels.
- HMMU blocks include five BMON instances with the visible declaration order `0`, `1`, `3`, `2`, `4`; consumers in `gaudi2_coresight.c` remap those into logical BMON ID order.
- HBM MC blocks use `USER_CTI_SECTION 0xA000` and large `FUNNEL_SECTION` values, mostly `0x30000`, with `HBM5_MC1_FUNNEL_SECTION 0x20000` at the tail of the HBM range.
- NIC0-NIC11 blocks repeat a 72-define template, but `NIC11_DBG_FUNNEL_NCH_SECTION` is absent because the file ends after `NIC11_DBG_FUNNEL_NCH_MAX_OFFSET`.
- Line 45067 closes `GAUDI2_BLOCKS_LINUX_DRIVER_H_`, so this is the final chunk of the header.

## Dependencies

Direct dependencies are minimal because the file is a standalone macro header. It depends only on the C preprocessor and on consumers using the same naming conventions.

Semantic dependencies are stronger:

- The constants must match the Gaudi2 hardware register map and any generator/source-of-truth used to emit `asic_reg` headers.
- Consumers depend on naming stability. For example, `mmDCORE3_MME_CTRL_STM_BASE`, `mmDCORE3_VDEC1_CS_ETF_BASE`, and `mmNIC11_DBG_FUNNEL_NCH_BASE` are referenced by exact macro name in Gaudi2 driver code.
- The `_MAX_OFFSET` and `_SECTION` values must stay consistent with block-size assumptions such as `HL_BLOCK_SIZE` in security/range code.
- The final header guard close depends on the opening guard and earlier include content outside this chunk.

Observed cross-file consumers include:

- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight.c`
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_security.c`

## Risks And Edge Cases

- A wrong base address would direct MMIO reads or writes to the wrong hardware block, which can break debug capture, security setup, or device initialization.
- A wrong `_SECTION` can affect range calculations even when `_MAX_OFFSET` is correct, because consumers may reserve or skip by section size rather than by the directly accessible register span.
- The line-range start is not a block boundary: `DCORE2_VDEC1_CS_ROM_TBL_SECTION` belongs to a triple whose `BASE` and `MAX_OFFSET` appear before line 42846.
- The file end is also not a complete triple for `NIC11_DBG_FUNNEL_NCH`; only `BASE` and `MAX_OFFSET` are present in this file. Any consumer expecting every `*_BASE` macro to have a matching `*_SECTION` macro would fail for this specific block.
- Repeated templates invite copy/paste or generator errors: NIC0-NIC11 differ mostly by high address bits, while HBM and DCORE families use similar component sequences with subtle section-size differences.
- Some logical orders differ from declaration order, notably HMMU BMON `3` preceding `2`; table consumers must not assume textual order is always logical numeric order.
- The `ull` suffix matters because addresses exceed small integer ranges and are used as MMIO address constants. Dropping it could change compile-time type behavior on some build configurations.
- Since these are macros, the compiler cannot validate address-map coherence, overlap, section coverage, or correspondence to actual hardware.

## Unresolved Cross-Chunk References

- The beginning of the `DCORE2_VDEC1_CS_ROM_TBL` triple is in the previous chunk, before line 42846.
- Earlier DCORE0-DCORE2 maps are outside this range, so symmetry across all DCOREs cannot be fully checked here.
- The opening header guard, includes, and earlier block definitions are outside this range.
- The generated source or hardware specification that defines the canonical Gaudi2 address map is not visible in this chunk.
- Consumers define the operational meaning of these addresses in separate files; this chunk does not show how coresight IDs, security ranges, or MMIO access helpers interpret each block.

