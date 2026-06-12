# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d6d9636506d3_0001: lines 1-4304
- chunk_4c88d6902b34_0002: lines 4305-4974

## Synthesized Findings

### chunk_d6d9636506d3_0001 lines 1-4304

# Chunk Research: chunk_d6d9636506d3_0001

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h`
Line range: 1-4304

## Scope and Purpose

This chunk is the first 4304 lines of an auto-generated Gaudi ASIC register-block map. It contains only preprocessor definitions: no functions, no structs, no executable statements, and no include directives beyond the local include guard. The exported API surface is a large set of C macros that name memory-mapped hardware block base addresses and their valid address spans.

The file begins with GPL-2.0 licensing, a HabanaLabs copyright notice, and an explicit auto-generated warning. The include guard is `GAUDI_BLOCKS_H_`.

## Macro API Pattern

Each hardware block is generally represented by a macro triplet:

- `mm<block>_BASE`: 64-bit base address, written with an `ull` suffix.
- `<block>_MAX_OFFSET`: maximum register offset within that block.
- `<block>_SECTION`: reserved section size or stride to the next generated region.

Consumers of this header are expected to combine these block base macros with register offsets from the matching Gaudi ASIC register headers. The header itself does not validate offsets, derive addresses, or encode access permissions.

The naming pattern is part of the ABI-like surface for the driver source: generated register headers and driver code can refer directly to symbols such as `mmMME0_CTRL_BASE`, `MME0_CTRL_MAX_OFFSET`, `mmDMA0_QM_BASE`, `mmTPC0_CFG_BASE`, or `mmKERNEL_TENSOR_14_TPC3_EML_TPC_CFG_BASE`.

## Register Regions Visible in This Chunk

Major regions covered by lines 1-4304:

- `mmNIC0_PHY0_BASE` starts at physical address `0x0ull`, with `NIC0_PHY0_MAX_OFFSET` but no visible `_SECTION` macro in this chunk.
- MME 0-3 primary blocks: `ACC`, `SBAB`, `PRTN`, `CTRL`, and `QM` ranges from `0x7FFC020000ull` through the `0x7FFC1E8000ull` area.
- MME controller sub-blocks for each MME: architectural view macros (`ARCH_*`) and four shadow views (`SHADOW_0_*` through `SHADOW_3_*`) covering tensor, AGU, descriptor, local, and remote control slices.
- SRAM bank/router grid: `SRAM_Y0_X0` through `SRAM_Y3_X7`, with paired `BANK` and `RTR` block definitions.
- SIF and NIF router/control regions: `SIF_RTR_0..7`, `SIF_RTR_CTRL_0..7`, `NIF_RTR_0..7`, and `NIF_RTR_CTRL_0..7`.
- CPU-side configuration and timing blocks: `CPU_CA53_CFG`, `CPU_IF`, and `CPU_TIMESTAMP`.
- Directional DMA interface and synchronization blocks for west/east and south/north quadrants: `DMA_IF_W_S`, `DMA_IF_E_S`, `DMA_IF_W_N`, `DMA_IF_E_N`, per-direction downstream channel blocks, PLL blocks, and `SYNC_MNGR_GLBL_*` / `SYNC_MNGR_OBJS_*`.
- DMA channel core and queue-manager blocks for channels 0-7: `DMA0_CORE/QM` through `DMA7_CORE/QM`.
- HBM controller windows `HBM0` through `HBM3`, GIC, PCIe wrapper/core/PHY/MSI, MMU/STLB, and PSOC peripheral windows.
- NIC 0-4 functional register blocks, including MAC channels, status, XPCS, core/aux, PHY, queue managers, QPCs, RX/TX sub-blocks, timing, PLL/PM, and gateway blocks. NIC4 is present through TX gateway in this chunk.
- TPC 0-7 CFG blocks. Each TPC has a repeated tensor configuration pattern: 16 `KERNEL_TENSOR_n_TPCm_CFG` blocks, a kernel sync-object block, `KERNEL_TPCm_CFG`, 16 `QM_TENSOR_n_TPCm_CFG` blocks, a QM sync-object block, `QM_TPCm_CFG`, `TPCm_E2E_CRED`, and `TPCm_QM`.
- CoreSight/debug/trace regions after the main functional windows: MME trace blocks, SRAM funnels, SIF/NIF funnels, DMA interface trace/BMON funnels, CPU trace/BMON blocks, DMA channel trace/BMON blocks, NIC/TPC funnels, PCIe trace/BMON blocks, MMU trace/BMON blocks, PSOC trace blocks, and NIC debug trace/BMON/funnel blocks.
- EML TPC debug/config region begins for TPC0-TPC3. This chunk fully covers TPC0, TPC1, and TPC2 EML blocks, and begins TPC3 EML TPC config through `KERNEL_TENSOR_14_TPC3_EML_TPC_CFG_SECTION`.

## Control Flow

There is no runtime control flow. The only preprocessing control flow is the include guard:

- `#ifndef GAUDI_BLOCKS_H_`
- `#define GAUDI_BLOCKS_H_`

The closing `#endif` is outside this chunk because the source file has 4974 total lines and this chunk ends at line 4304.

Logical control flow exists only in the generated ordering: macros are grouped by hardware address space and repeated by unit index. Driver code that includes this file will depend on these compile-time constants for register address calculation.

## State Model

This chunk does not allocate or mutate software state. It describes hardware address state as constants:

- Base addresses are absolute Gaudi register-map addresses.
- Maximum offsets describe the last valid or generated offset for each block.
- Section sizes appear to describe the address span reserved for each block or the spacing to the next block.

Several repeated hardware arrays are visible:

- Four MME instances, each with matching ACC/SBAB/PRTN/CTRL/QM and control-shadow patterns.
- A 4-by-8 SRAM grid with bank/router definitions and later funnel definitions.
- Eight SIF routers and eight NIF routers, each with control and funnel blocks.
- Eight DMA engines, each with core/QM blocks and later trace/BMON sub-blocks.
- Eight TPC functional blocks and at least four EML TPC debug/config groups, with the fourth group cut off by the chunk boundary.
- NIC functional blocks for NIC0-NIC4 and debug blocks for NIC0 onward.

## Dependencies and Integration

Direct dependencies in this chunk are minimal:

- No other headers are included.
- No typedefs, enums, constants, or functions from other files are required to parse the macros.
- The macros depend semantically on the generated Gaudi register-map source used to produce this file.

Likely integration points visible from naming:

- `mm..._BASE` symbols are consumed by Gaudi driver register access code and by other generated register headers that define offsets within these blocks.
- Queue-manager blocks (`*_QM`, `QM_*`) integrate with DMA, TPC, MME, and NIC command submission paths.
- Sync-manager and sync-object blocks integrate with scheduler/event synchronization code.
- PCIe, MMU/STLB, PSOC, GIC, HBM, NIC, DMA, TPC, and MME block names match Gaudi hardware subsystems used by the broader Habanalabs driver.
- CoreSight-style names (`STM`, `CTI`, `ETF`, `ETR`, `SPMU`, `FUNNEL`, `BMON`) identify debug, trace, performance, and bus-monitoring windows that likely pair with diagnostics or profiling code.

## Risks and Edge Cases

- Because this file is auto-generated, manual edits would be fragile and may be overwritten. The warning at the top strongly implies changes should be made in the generator or source register database.
- The macros are untyped preprocessor constants. Misusing a base macro with an offset from the wrong block will compile but can target an incorrect hardware register.
- The first visible block, `mmNIC0_PHY0_BASE`, has a base and max offset but no visible `_SECTION` companion in this chunk. This may be intentional generator output or the companion may not exist.
- Some generated sections are much larger than their max offsets, so consumers must not treat `_SECTION` as a valid maximum register offset.
- Repeated generated patterns create a high risk of copy/paste or generator naming anomalies. A visible example is `mmMME2_MME2_ACC_ETF_BASE` at line 2763, whose duplicated `MME2` prefix differs from neighboring MME trace block names.
- The SRAM funnel list around lines 2985-2988 defines `SRAM_Y3_X4_FUNNEL` before `SRAM_Y3_X3_FUNNEL`, while the addresses continue monotonically. This may be an intentional naming/address mapping, but it is a generated-order irregularity to preserve when cross-checking.
- The chunk ends mid-pattern inside TPC3 EML TPC config macros. Any analysis of TPC3 EML or later blocks must be merged with the next chunk.
- All numeric addresses use `ull`; code that stores these in narrower integer types can truncate addresses.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is not in this chunk.
- TPC3 EML TPC config is incomplete here. The next chunk should continue after `KERNEL_TENSOR_14_TPC3_EML_TPC_CFG_SECTION`, likely with `KERNEL_TENSOR_15_TPC3_EML_TPC_CFG_*`, sync-object, QM tensor, QM sync-object, TPC3 EML QM/CS, and later EML TPC groups.
- NIC debug blocks continue beyond the range covered here; this chunk reaches through NIC debug and then TPC EML regions but not the whole generated map.
- The complete file likely contains further block definitions after line 4304 and the final include-guard terminator. The per-file merged report should reconcile this chunk's partial inventory with the later chunk reports.


### chunk_4c88d6902b34_0002 lines 4305-4974

# Chunk Research: chunk_4c88d6902b34_0002

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h`  
Line range: 4305-4974

## Scope

This chunk is the final portion of the Gaudi block-address header. It consists entirely of C preprocessor `#define` constants for memory-mapped hardware block base addresses, maximum offsets, and section sizes, followed by the file's closing include guard at line 4974. There are no functions, types, inline helpers, conditionals, or executable statements in this range.

The visible register-map coverage starts inside the `TPC3_EML_TPC_CFG` macro family, then defines the full visible block families for `TPC4`, `TPC5`, `TPC6`, and most of `TPC7`.

## APIs And Macro Surface

The API exposed by this chunk is a set of compile-time constants consumed by Gaudi driver code that needs to address ASIC blocks. The naming pattern is regular:

- `mm<block>_BASE` constants are 64-bit physical or MMIO base addresses with an `ull` suffix.
- `<block>_MAX_OFFSET` constants define the largest offset range expected for a block.
- `<block>_SECTION` constants define the section span used by the generated block map.

The chunk exposes the tail of `TPC3`:

- `mmKERNEL_TENSOR_15_TPC3_EML_TPC_CFG_BASE`, plus its `MAX_OFFSET` and `SECTION`.
- `mmKERNEL_SYNC_OBJECT_TPC3_EML_TPC_CFG_BASE`, `mmKERNEL_TPC3_EML_TPC_CFG_BASE`.
- `mmQM_TENSOR_0_TPC3_EML_TPC_CFG_BASE` through `mmQM_TENSOR_15_TPC3_EML_TPC_CFG_BASE`.
- `mmQM_SYNC_OBJECT_TPC3_EML_TPC_CFG_BASE`, `mmQM_TPC3_EML_TPC_CFG_BASE`.
- `mmTPC3_EML_TPC_QM_BASE` and `mmTPC3_EML_CS_BASE`.

The chunk then defines repeated EML block sets for `TPC4`, `TPC5`, `TPC6`, and `TPC7`:

- ROM table: `mmTPC<N>_ROM_TABLE_BASE`, max offset `0x1000`, section `0x1000`.
- CoreSight or trace/debug style blocks: `EML_SPMU`, `EML_ETF`, `EML_STM`, `EML_CTI`, `EML_FUNNEL`.
- Bus monitors: `EML_BUSMON_0` through `EML_BUSMON_3`.
- TPC configuration: `EML_CFG`, `EML_TPC_CFG`.
- Kernel tensor configuration: `KERNEL_TENSOR_0` through `KERNEL_TENSOR_15` under `TPC<N>_EML_TPC_CFG`.
- Kernel sync object and kernel TPC config subblocks.
- Queue-manager tensor configuration: `QM_TENSOR_0` through `QM_TENSOR_15` under `TPC<N>_EML_TPC_CFG`.
- Queue-manager sync object and QM TPC config subblocks.
- TPC queue manager block: `mmTPC<N>_EML_TPC_QM_BASE`.
- Control/status block: `mmTPC<N>_EML_CS_BASE`.

For `TPC4` through `TPC7`, the top-level TPC base stride is `0x200000`:

- `TPC4_ROM_TABLE_BASE`: `0x7FFF800000`
- `TPC5_ROM_TABLE_BASE`: `0x7FFFA00000`
- `TPC6_ROM_TABLE_BASE`: `0x7FFFC00000`
- `TPC7_ROM_TABLE_BASE`: `0x7FFFE00000`

Within each full TPC block, the repeated addresses follow the same layout. Examples:

- `EML_TPC_CFG_BASE` is at `ROM_TABLE_BASE + 0x41000`.
- Kernel tensor bases start at `EML_TPC_CFG_BASE + 0x400` and advance by `0x38`.
- Kernel sync object base is at `EML_TPC_CFG_BASE + 0x780`.
- Kernel TPC config base is at `EML_TPC_CFG_BASE + 0x788`.
- QM tensor bases start at `EML_TPC_CFG_BASE + 0xA00` and advance by `0x38`.
- QM sync object base is at `EML_TPC_CFG_BASE + 0xD80`.
- QM TPC config base is at `EML_TPC_CFG_BASE + 0xD88`.
- `EML_TPC_QM_BASE` is at `ROM_TABLE_BASE + 0x42000`.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor-control visible here is the closing include guard:

- Line 4974 closes `GAUDI_BLOCKS_H_` with `#endif`.

The include guard opening is outside this chunk and must be resolved by earlier lines. Since this chunk ends the file, any macros missing before line 4974 are not defined later in this header.

## State And Data Model

The state represented here is static hardware address-map state for Gaudi TPC EML blocks. The constants encode:

- Base MMIO addresses for individual blocks.
- Legal or expected maximum offsets per block.
- Section spans used to describe block address windows.

Notable repeated size values:

- Most small EML trace/debug blocks use `MAX_OFFSET 0x1000` and `SECTION 0x1000`.
- `EML_STM` uses `MAX_OFFSET 0x1000` and `SECTION 0x2000`.
- `EML_BUSMON_3` uses `MAX_OFFSET 0x1000` and `SECTION 0x36000`, much larger than bus monitors 0-2.
- `EML_CFG` uses `MAX_OFFSET 0x3380` and `SECTION 0x1000`, so the maximum offset exceeds the section size. Consumers need to understand whether `SECTION` means register-map stride/group size rather than an access bound.
- `EML_TPC_CFG` uses `MAX_OFFSET 0xE400` and `SECTION 0x4000`.
- Tensor subblocks use `MAX_OFFSET 0x3800` and `SECTION 0x3800`.
- Sync-object subblocks use `MAX_OFFSET 0x8000` and `SECTION 0x8000`.
- Kernel and QM TPC config subblocks use `MAX_OFFSET 0xB800` and `SECTION 0x2780`.
- `EML_TPC_QM` uses `MAX_OFFSET 0xD040` and `SECTION 0x1BD000`.
- `EML_CS` uses `MAX_OFFSET 0x1000`; section is present for `TPC3`, `TPC4`, `TPC5`, and `TPC6`.

The `ull` suffix on base constants matters because these addresses exceed 32-bit range. Offset and section constants do not use a suffix in this chunk, so arithmetic involving them depends on the consumer expression type and usual integer promotions.

## Dependencies

This chunk depends on the surrounding generated header conventions rather than local declarations:

- Consumers must include this header to resolve symbolic block names into numeric MMIO addresses.
- The `mm` prefix convention is shared with other Gaudi ASIC register headers and likely used by generated register access code or tables.
- Driver code that computes per-TPC addresses may depend on the regular naming and numeric stride shown here.
- The include guard `GAUDI_BLOCKS_H_` is opened before this chunk and closed in this chunk.

There are no local includes, typedefs, enums, structs, or functions in the range. There are also no direct references to symbols defined elsewhere, only new macro definitions.

## Risks

- The range starts at line 4305 in the middle of the larger `TPC3` map. A reader using only this chunk sees the tail of `TPC3` but not its ROM, trace/debug, EML config, or kernel tensor 0-14 definitions.
- The macro families are highly repetitive and generated-looking. Manual edits are risky because a single typo in a base address, tensor index, suffix, max offset, or section value would silently compile and could route MMIO access to the wrong hardware block.
- `SECTION` is not always greater than or equal to `MAX_OFFSET`. For example, `TPC<N>_EML_CFG_MAX_OFFSET` is `0x3380` while `TPC<N>_EML_CFG_SECTION` is `0x1000`; `KERNEL_TPC<N>_EML_TPC_CFG_MAX_OFFSET` is `0xB800` while section is `0x2780`; and `EML_TPC_QM_SECTION` is much larger than its max offset. Consumers must not assume `SECTION` is a simple bounds limit without checking the generated-header semantics.
- The `TPC7_EML_CS` block at lines 4971-4972 defines `mmTPC7_EML_CS_BASE` and `TPC7_EML_CS_MAX_OFFSET`, but no visible `TPC7_EML_CS_SECTION` appears before the file closes at line 4974. Earlier TPCs in this chunk include `TPC<N>_EML_CS_SECTION 0x1000`. This asymmetry may be intentional generator output, a truncation/omission in the source header, or a split-boundary artifact from upstream generation, but because line 4974 is the file end guard there is no later definition in this file.
- Since base addresses are 64-bit but offset constants are unsuffixed, careless consumers could overflow if they store computed addresses in 32-bit types.

## Unresolved Cross-Chunk References

- The `TPC3` macro family begins before this chunk. Lines before 4305 must be consulted for `TPC3_ROM_TABLE`, `TPC3_EML_*`, `TPC3_EML_CFG`, `TPC3_EML_TPC_CFG`, and `KERNEL_TENSOR_0` through `KERNEL_TENSOR_14` definitions.
- The opening of `GAUDI_BLOCKS_H_` is outside this chunk. This chunk only shows its closing `#endif`.
- The semantic meaning of `MAX_OFFSET` versus `SECTION` is not defined in this chunk. Other generated headers, register-access helpers, or generator metadata are needed to confirm how consumers interpret these values.
- The missing visible `TPC7_EML_CS_SECTION` has no resolution within this file after line 4972 because the header closes at line 4974. Cross-checking the generator source or adjacent ASIC block headers would be needed to determine whether this is expected.

