# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0b4a11bcde71_0001: lines 1-2438
- chunk_d567616f0b44_0002: lines 2439-4850
- chunk_f44d1de52a97_0003: lines 4851-5224

## Synthesized Findings

### chunk_0b4a11bcde71_0001 lines 1-2438

# Chunk Research: chunk_0b4a11bcde71_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Line range: 1-2438

## Scope

This chunk is the first part of an AMDGPU generated register-offset header for SDMA 4.4.0 hardware. It contains the file license, include guard, two complete SDMA instance address blocks, and the start of the third SDMA instance address block:

- Lines 1-24 contain the AMD copyright/MIT-style license text and `_sdma_4_4_0_OFFSET_HEADER` include guard.
- Lines 27-1070 define the complete `sdma0_sdma0dec` address block, documented with base address `0x4980`.
- Lines 1073-2108 define the complete `sdma0_sdma1dec` address block, documented with base address `0x6180`.
- Lines 2111-2438 define the beginning of the `sdma0_sdma2dec` address block, documented with base address `0x78000`, through `regSDMA2_PAGE_MIDCMD_DATA9_BASE_IDX`.

The chunk is macro-only. It declares no C functions, structs, enums, storage, or executable logic.

## APIs And Macros

The public surface is a set of preprocessor constants consumed by AMDGPU driver code:

- `regSDMA0_*`, `regSDMA1_*`, and `regSDMA2_*` constants name MMIO register offsets for SDMA instances 0, 1, and 2.
- Every visible register offset has a paired `*_BASE_IDX` macro. All visible `*_BASE_IDX` values in this chunk are `0`.
- Global/common SDMA power-gating macros appear only in the SDMA0 block: `regSDMA_POWER_GATING`, `regSDMA_PGFSM_CONFIG`, `regSDMA_PGFSM_WRITE`, and `regSDMA_PGFSM_READ`.
- Per-instance correctable-error configuration macros appear as `regCC_SDMA0_EDC_CONFIG`, `regCC_SDMA1_EDC_CONFIG`, and `regCC_SDMA2_EDC_CONFIG`.

The visible register families include SDMA microcode upload and metadata registers (`UCODE_ADDR`, `UCODE_DATA`, `UCODE_CHECKSUM`, `ID`, `VERSION`), control and clocking (`POWER_CNTL`, `CLK_CTRL`, `CNTL`, `FREEZE`, `PHASE*_QUANTUM`), status and diagnostics (`STATUS*_REG`, `ERROR_LOG`, `RAS_STATUS`, `EDC_COUNTER`, `EDC_COUNTER2`, `PERFCNT_*`), address translation/cache support (`GB_ADDR_CONFIG`, `UTCL1_*`, `PHYSICAL_ADDR_*`), and command processor contexts.

The command-context macro sets are highly regular:

- `GFX_*` registers start at `regSDMA0_GFX_RB_CNTL` line 189, `regSDMA1_GFX_RB_CNTL` line 1227, and `regSDMA2_GFX_RB_CNTL` line 2265.
- `PAGE_*` registers start at `regSDMA0_PAGE_RB_CNTL` line 279, `regSDMA1_PAGE_RB_CNTL` line 1317, and `regSDMA2_PAGE_RB_CNTL` line 2355.
- `RLC0_*` through `RLC7_*` are fully present for SDMA0 and SDMA1. Each RLC queue block contains ring-buffer control/base/read-pointer/write-pointer registers, IB control/base/size registers, context status and doorbell registers, status/log/watermark registers, CSA address registers, preempt/minor pointer registers, and `MIDCMD_DATA*`/`MIDCMD_CNTL` registers.

## Control Flow

There is no runtime control flow in this header. The only compile-time control flow is the include guard:

- If `_sdma_4_4_0_OFFSET_HEADER` is not defined, the macro definitions are made available.
- If it is already defined, the preprocessor suppresses the whole header body.

Runtime behavior is introduced by consumers. The direct in-tree consumer found for this header is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`, which includes both this offset header and `sdma_4_4_0_sh_mask.h`. That driver uses these constants with `RREG32`, `WREG32`, `SOC15_REG_ENTRY`, and helper logic such as `sdma_v4_4_get_reg_offset()`.

## State And Data Model

The state represented here is static hardware register layout, not mutable software state. The numeric values are register offsets:

- SDMA0 offsets begin at `0x0000` for `regSDMA0_UCODE_ADDR`.
- SDMA1 offsets mirror the SDMA0 layout with a `0x0600` offset. For example, SDMA0 `GFX_RB_CNTL` is `0x0080`, while SDMA1 `GFX_RB_CNTL` is `0x0680`.
- SDMA2 starts much farther away at `0x1cda0`, matching the SDMA2 offset constant used by the v4.4 driver.

The first 2438 lines contain 2403 `#define` lines: 1032 SDMA0-prefixed definitions, 1032 SDMA1-prefixed definitions, 324 SDMA2-prefixed definitions, 8 global `regSDMA_*` definitions, and 6 `regCC_*` definitions. The count includes paired offset and base-index macros.

The layout is generated and pattern-based. For full SDMA0 and SDMA1 blocks, each context family uses fixed relative spacing: `GFX`, `PAGE`, and `RLC0` through `RLC7` each carry the same conceptual fields with instance-specific numeric offsets. SDMA2 follows the same pattern through the visible part of its `PAGE_*` block, but the chunk boundary interrupts it.

## Dependencies

- This header depends only on the C preprocessor. It does not include other headers.
- Meaningful register-field interpretation depends on the sibling mask/shift header `sdma/sdma_4_4_0_sh_mask.h`; this offset header identifies registers, while the mask header identifies fields inside them.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` is the visible direct consumer. It includes this file at line 24 and uses SDMA0 offsets with instance deltas such as `SDMA1_REG_OFFSET 0x600` and `SDMA2_REG_OFFSET 0x1cda0`.
- Register access depends on the broader AMDGPU/SOC15 infrastructure: `adev->reg_offset[...]`, `SOC15_REG_ENTRY`, `RREG32`, and `WREG32`.
- The generated macro names must remain synchronized with AMD hardware register databases and with any generated `mm...` aliases or field masks used elsewhere in the AMDGPU driver tree.

## Risks

- Manual edits are high risk. These constants are hardware ABI data: an incorrect offset can redirect MMIO reads or writes to the wrong register, causing failed initialization, incorrect RAS accounting, broken command submission, or hangs.
- The regular layout encourages arithmetic reuse. In `sdma_v4_4.c`, the helper is documented as using SDMA0 offsets to calculate all SDMA instance offsets. If a caller mixes already instance-adjusted macros such as `regSDMA1_*` with an added instance delta, the resulting address would be double-offset.
- SDMA2 is incomplete in this chunk. Any analysis or transformation that assumes all visible instances are complete would be wrong for line range 1-2438.
- `regSDMA_POWER_GATING` and `regSDMA_PGFSM_*` are not instance-prefixed even though they appear in the SDMA0 block. Automated grouping by prefix may misclassify these as missing for SDMA1/SDMA2 or as unrelated globals.
- The header contains only offsets, not access semantics. Read-only, write-only, write-one-to-clear, polling, and reset behavior must be learned from hardware documentation, field masks, and driver usage.
- The `BASE_IDX` values are all `0` in this chunk. Code generators or consumers should not hard-code that assumption for other generated ASIC headers without checking them.

## Unresolved Cross-Chunk References

- Lines 2439-4850 continue the same source file in `chunk_d567616f0b44_0002`; the visible SDMA2 `PAGE_MIDCMD_*` sequence ends at `DATA9_BASE_IDX` in this chunk, so the rest of that sequence and later SDMA2 RLC queue blocks are outside this report.
- Lines 4851-5224 continue in `chunk_f44d1de52a97_0003`; later SDMA instance data and the final `#endif` are outside this chunk.
- Field names referenced by consumers, such as RAS counter bitfields for `EDC_COUNTER` and `EDC_COUNTER2`, are not defined here and must be resolved through `sdma_4_4_0_sh_mask.h`.
- The hardware meaning of each register family is only inferable from names and consumer use in this chunk; authoritative semantics require the generated mask header, the SDMA v4.4 driver, and hardware documentation.


### chunk_d567616f0b44_0002 lines 2439-4850

# Chunk Research: chunk_d567616f0b44_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Line range: 2439-4850

## Scope

This chunk is a middle slice of the generated AMD SDMA 4.4.0 register-offset header. It contains C preprocessor constants for SDMA MMIO register offsets and their matching `_BASE_IDX` selector macros.

The range starts inside the tail of the `sdma0_sdma2dec` address block at `regSDMA2_PAGE_MIDCMD_DATA10` and continues through all SDMA2 RLC queues, the complete `sdma0_sdma3dec` block, and most of `sdma0_sdma4dec`. It ends mid-`SDMA4_RLC3` at `regSDMA4_RLC3_MIDCMD_DATA1_BASE_IDX`; later `SDMA4_RLC3` mid-command registers and `SDMA4_RLC4..7` are outside this chunk.

The content is data-only. In this range there are 2,404 `#define` lines: 1,202 register or CC offset macros and 1,202 matching `_BASE_IDX` macros. There are no functions, structs, enums, conditionals, loops, inline helpers, or executable C statements.

## APIs And Data Defined

The exported API surface is the macro set whose names begin with `regSDMA2_`, `regSDMA3_`, `regSDMA4_`, `regCC_SDMA3_`, and `regCC_SDMA4_`. Consumers include this header and pass selected offsets to AMDGPU/SOC15 register-access helpers or use them in register tables.

Visible macro families are:

- `SDMA2_PAGE` tail: only `MIDCMD_DATA10` and `MIDCMD_CNTL` are visible in this chunk. The rest of the page queue register family begins before line 2439.
- `SDMA2_RLC0` through `SDMA2_RLC7`: complete repeated RLC queue blocks. Each RLC block defines ring-buffer control/base/read/write pointer offsets, write-pointer polling, read-pointer memory address, indirect-buffer registers, skip/context/doorbell/status registers, CSA address registers, preempt/dummy/AQL/minor-pointer controls, and `MIDCMD_DATA0..10` plus `MIDCMD_CNTL`.
- `SDMA3` global instance block under `sdma0_sdma3dec` at base address `0x79000`: microcode address/data/checksum, VF enable, context-group boundary, power/clock/control/chicken, GB address configuration, fetch/status/program/read-burst/HBM/freeze/phase/BA/ID/version/EDC/CC/atomic/UTCL1/physical/error/public dummy/F32/perfcnt/CRD/ULV/EA/status4/scratch/CE/RAS/clock-status registers.
- `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0..7`: complete queue-channel register blocks following the same ring-buffer, IB, doorbell, status, CSA, preempt, AQL, pointer-update, and mid-command layout.
- `SDMA4` global instance block under `sdma0_sdma4dec` at base address `0x7a000`: the same global SDMA instance register families as SDMA3, including `regCC_SDMA4_EDC_CONFIG`.
- `SDMA4_GFX`, `SDMA4_PAGE`, and `SDMA4_RLC0..2`: complete queue-channel blocks matching the SDMA3 layout.
- `SDMA4_RLC3`: partial queue block from `RB_CNTL` through `MIDCMD_DATA1`; the remaining mid-command data/control registers continue after this chunk.

Every non-CC register macro has a paired `_BASE_IDX` macro with value `0` in this slice. The numeric offsets are already expanded values, not local zero-based offsets within the textual address block. For example, SDMA3 starts at `regSDMA3_UCODE_ADDR 0x1d1a0`, and SDMA4 starts at `regSDMA4_UCODE_ADDR 0x1d5a0`.

## Control Flow

There is no runtime control flow in this chunk. Ordering is generated textual ordering by SDMA instance and repeated queue channel.

The indirect consuming flow is:

1. A SDMA 4.4 implementation includes `sdma_4_4_0_offset.h` and its matching `sdma_4_4_0_sh_mask.h`.
2. Driver code selects an offset macro for a register in an SDMA instance or queue.
3. The offset is combined with SOC15/amdgpu register-base machinery or passed through helper code that derives per-instance addresses.
4. Register reads/writes affect hardware SDMA state such as firmware loading, queue setup, ring pointers, doorbells, RAS counters, performance counters, UTCL1 behavior, preemption, and mid-command save/restore state.

The visible direct include in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`. That file defines per-instance offsets for SDMA1..4 and a helper that maps SDMA0-relative offsets to a selected SDMA instance for register access. The chunk itself does not invoke those helpers.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes. Its macros become compile-time constants.

State affected by consumers includes:

- SDMA firmware interface state through `UCODE_ADDR`, `UCODE_DATA`, and `UCODE_CHECKSUM`.
- Instance control and mode state through VF enable, context grouping, power, clock, control, chicken, GB address configuration, BA threshold, phase quantum, HBM page, freeze, relax-ordering, and RAS/status registers.
- RAS and error-counting state through EDC counters, `regCC_SDMA*_EDC_CONFIG`, `ERROR_LOG`, and `RAS_STATUS`.
- Address translation and memory-system behavior through `UTCL1_*`, physical address, EA debug/address-index, CRD, and ULV controls.
- Queue execution state for GFX, PAGE, and RLC channels through ring-buffer base/read/write pointers, write-pointer poll addresses, IB base/size/read pointer, skip/context status, doorbell and doorbell offset/log, CSA save area addresses, preempt controls, AQL controls, and minor pointer update.
- Mid-command state through `MIDCMD_DATA*` and `MIDCMD_CNTL`, likely used by command preemption or context save/restore paths.
- Performance and diagnostic state through perfcounter configuration/value pairs, public dummy registers, scratch RAM address/data, F32 controls/counters, and status registers.

Because this is an offset header, semantic meaning of individual bits is not present here. Bit layout and field names live in the matching shift/mask header.

## Dependencies

- Matching field masks and shifts are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`.
- The direct C include found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`, which includes this offset header, the matching shift/mask header, `soc15.h`, and AMDGPU/RAS headers.
- AMDGPU register access depends on helpers/macros such as `RREG32`, `WREG32`, SOC15 register entry/field helpers, and per-instance offset translation.
- The generated header guard and license/header comments are outside this chunk at the top of the file; the closing `#endif` is outside this chunk at the bottom.
- Adjacent generated headers `sdma_4_4_2_offset.h` and `sdma_4_4_2_sh_mask.h` exist in the same directory for a nearby SDMA revision, but this chunk belongs specifically to SDMA 4.4.0.

## Risks And Invariants

- Numeric offsets are an ASIC ABI. A one-digit change can compile cleanly while redirecting a register access to the wrong hardware register.
- Macro names are API tokens. Consumers may reference exact names or use token-pasting patterns over instance/channel/register names; renaming, changing `reg`/`regCC` prefixes, or changing queue indices would be a source-level break.
- `_BASE_IDX` values are uniformly `0` in this chunk and must stay paired with the correct register macro. Losing or misaligning a `_BASE_IDX` macro can break SOC15 register table construction even when the offset macro remains present.
- The repeated RLC blocks are regular but not self-validating. Off-by-one queue numbering or copy/paste drift across `RLC0..7` would be hard to detect by compilation alone.
- The chunk starts and ends inside generated blocks. Completeness checks that only inspect this range may falsely report missing `SDMA2_PAGE` or `SDMA4_RLC3` registers unless merged with neighboring chunks.
- Several register names imply high-impact hardware state, including doorbells, write pointers, preemption, CSA addresses, RAS counters, and UTCL1 controls. Incorrect offsets can affect queue execution, GPU reset/recovery, fault handling, or diagnostics.
- There is no local provenance for the generated numbers. Correctness depends on the upstream AMD register database/generator, not on logic in this repository.

## Unresolved Cross-Chunk References

- The `sdma0_sdma2dec` block starts before line 2439. This chunk only sees the tail of `SDMA2_PAGE`; earlier `SDMA2` global, `GFX`, and most `PAGE` offsets are in the previous chunk.
- The `SDMA4_RLC3` block continues after line 4850 with `MIDCMD_DATA2..10` and `MIDCMD_CNTL`; `SDMA4_RLC4..7` and the closing `#endif` are also outside this chunk.
- Field-level interpretation for every offset requires `sdma_4_4_0_sh_mask.h`, which is outside this chunk.
- Use-site behavior for most queue macros is not visible from this header slice. The visible include user `sdma_v4_4.c` mainly shows include and per-instance register-offset machinery; broader read/write paths may reference these macros indirectly or through tables in adjacent code.
- The relationship between the textual address-block base comments and the already-expanded macro values requires whole-file context and the SOC15 register-base model; this chunk alone should not be treated as a complete address map.


### chunk_f44d1de52a97_0003 lines 4851-5224

# Chunk Research: chunk_f44d1de52a97_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Line range: 4851-5224

## Scope

This chunk is the final section of the generated SDMA 4.4.0 register-offset header. It contains only preprocessor definitions and the closing `#endif` for the file include guard. There are no functions, structs, enum declarations, inline helpers, executable statements, or comments in the requested line range.

The chunk begins inside the `regSDMA4_RLC3_*` MIDCMD register group, then defines complete RLC queue register groups for `regSDMA4_RLC4_*`, `regSDMA4_RLC5_*`, `regSDMA4_RLC6_*`, and `regSDMA4_RLC7_*`. Every register macro has a paired `<register>_BASE_IDX` macro, and every base index in this chunk is `0`.

## APIs And Macro Surface

The public surface exposed by this chunk is a set of C preprocessor constants for SDMA4 RLC queue register offsets:

- Tail of `regSDMA4_RLC3_MIDCMD_*`: lines 4851-4870 define `MIDCMD_DATA2` through `MIDCMD_DATA10` and `MIDCMD_CNTL`, with offsets `0x1d81a` through `0x1d823`.
- Full `regSDMA4_RLC4_*` block: lines 4871-4958 define ring-buffer, indirect-buffer, context, doorbell, preemption, AQL, pointer-update, and MIDCMD registers from `regSDMA4_RLC4_RB_CNTL` at `0x1d830` through `regSDMA4_RLC4_MIDCMD_CNTL` at `0x1d87b`.
- Full `regSDMA4_RLC5_*` block: lines 4959-5046 define the same register pattern from `regSDMA4_RLC5_RB_CNTL` at `0x1d888` through `regSDMA4_RLC5_MIDCMD_CNTL` at `0x1d8d3`.
- Full `regSDMA4_RLC6_*` block: lines 5047-5134 define the same register pattern from `regSDMA4_RLC6_RB_CNTL` at `0x1d8e0` through `regSDMA4_RLC6_MIDCMD_CNTL` at `0x1d92b`.
- Full `regSDMA4_RLC7_*` block: lines 5135-5222 define the same register pattern from `regSDMA4_RLC7_RB_CNTL` at `0x1d938` through `regSDMA4_RLC7_MIDCMD_CNTL` at `0x1d983`.
- Include-guard close: line 5224 closes `_sdma_4_4_0_OFFSET_HEADER`.

For each RLC queue, the register families follow this order:

- Ring buffer setup and producer/consumer pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue/context status and notification: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, and `DOORBELL_OFFSET`.
- Save/preemption and polling support: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `IB_SUB_REMAIN`, `PREEMPT`, `DUMMY_REG`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`, `RB_AQL_CNTL`, and `MINOR_PTR_UPDATE`.
- Mid-command save/restore registers: `MIDCMD_DATA0` through `MIDCMD_DATA10`, plus `MIDCMD_CNTL`.

The offset pattern is regular. `RLC4`, `RLC5`, `RLC6`, and `RLC7` start at `0x1d830`, `0x1d888`, `0x1d8e0`, and `0x1d938` respectively, a stride of `0x58` registers per RLC queue. Within each queue, `STATUS` begins `0x28` after `RB_CNTL`, and `MIDCMD_DATA0` begins `0x40` after `RB_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control-flow effect is the final `#endif`, which closes the header guard opened earlier in the file. Inclusion of this header makes the macros available to C translation units; omission or corruption of the closing guard would affect preprocessing of all later included text in the same translation unit.

Any operational control flow involving these registers is downstream. Code that includes this header can pass these macro offsets into AMDGPU register access helpers such as `RREG32`, `WREG32`, or SOC15 register helpers, but this chunk itself does not invoke those helpers.

## State Modeled By The Registers

The macros model memory-mapped hardware register addresses for SDMA engine 4 RLC queues 3 through 7:

- Ring-buffer state: base addresses, high-address halves, read pointers, write pointers, write-pointer polling control, and read-pointer writeback addresses.
- Indirect-buffer state: IB control, read pointer, current offset, base address, and submitted size.
- Queue status and scheduling state: context status, current status, skip control, watermark, minor pointer update, and AQL control.
- Doorbell state: doorbell register, doorbell log, and doorbell offset for queue notification.
- Context save/preempt state: context-save-area low/high address, remaining IB sub-work, preempt control, and dummy register.
- Mid-command state: `MIDCMD_DATA*` and `MIDCMD_CNTL` likely provide hardware-visible state for saving or resuming an in-flight SDMA command sequence.

The `_BASE_IDX` constants are all `0`, tying these offsets to the same register-base index used by the rest of this `regSDMA*` generated header. Other SDMA 4.x generated headers in the tree may use `mmSDMA*` names and base index `1`, so callers must not assume base-index compatibility across generated header variants.

## Dependencies

This chunk depends on the earlier header structure:

- The file-level license and include guard are opened before this range.
- Earlier chunks define SDMA0-SDMA4 global and lower RLC queue offsets; this chunk closes the register map and cannot stand alone as a complete header without the preceding lines.
- Bit definitions for these registers, where present, are not in this file. The matching mask/shift header included by `sdma_v4_4.c` is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`.

The direct C consumer visible in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`, which includes both `sdma/sdma_4_4_0_offset.h` and `sdma/sdma_4_4_0_sh_mask.h`. That source primarily uses SDMA0 offsets plus per-instance offsets for RAS handling in the sampled code, but inclusion makes this chunk's SDMA4 RLC macro names part of the available compile-time register namespace.

## Risks And Invariants

- Generated-header risk: these constants are hardware ABI data. A single mistyped offset or base index can direct MMIO reads/writes to the wrong register, causing queue hangs, bad doorbell routing, incorrect preemption, or context corruption.
- Partial-group risk at the chunk boundary: lines 4851-4870 are only the tail of `RLC3_MIDCMD`. The corresponding `RLC3` ring-buffer, IB, status, and `MIDCMD_DATA0/1` macros are in the previous chunk.
- End-of-file risk: this range contains the closing `#endif`. Removing or moving it would break preprocessing for every inclusion of `sdma_4_4_0_offset.h`.
- Pattern dependency: `RLC4` through `RLC7` follow a regular `0x58` stride and have the same internal register ordering. Any future regenerated copy should preserve that pattern unless the hardware spec changes.
- Naming compatibility risk: these macros use `regSDMA4_RLC*` names, while nearby SDMA4 generated headers can expose `mmSDMA4_RLC*` names with different relative offsets and base indices. Consumers must include the header matching the target ASIC/register addressing scheme.
- Sparse offset risk: each RLC queue has holes between `DOORBELL` and `STATUS`, between `CSA_ADDR_HI` and `IB_SUB_REMAIN`, and between `MINOR_PTR_UPDATE` and `MIDCMD_DATA0`. These gaps appear intentional in the generated map and should not be compacted by consumers.

## Unresolved Cross-Chunk References

- The file-level address block and base-address comments are above this range. Those earlier lines are needed to explain the physical aperture backing these offset values.
- The beginning of the `regSDMA4_RLC3_*` block is in the previous chunk, including `RLC3_RB_*`, `RLC3_IB_*`, status/doorbell/context/preempt registers, and `RLC3_MIDCMD_DATA0/1`.
- Earlier chunks define SDMA0-SDMA3 and likely earlier SDMA4 RLC queue groups. Those are required to compare whether RLC queue layouts and strides are uniform across all SDMA instances.
- Register field semantics are outside this offset file and should be read from `sdma_4_4_0_sh_mask.h` or the relevant AMD register specification.
- Runtime usage of these exact `regSDMA4_RLC4` through `regSDMA4_RLC7` macros was not visible outside this header in the sampled `rg` searches; downstream use may be indirect, generated, or absent in this source subset.

