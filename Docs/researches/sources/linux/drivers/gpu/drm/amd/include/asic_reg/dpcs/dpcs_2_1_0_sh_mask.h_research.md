# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9e0a5e607028_0001: lines 1-2384
- chunk_9ec28c4a6c5d_0002: lines 2385-3430

## Synthesized Findings

### chunk_9e0a5e607028_0001 lines 1-2384

# Chunk Research: chunk_9e0a5e607028_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`
Line range: 1-2384

## Scope and Structure

This chunk is the first 2384 lines of a generated AMD DRM ASIC register bitfield header for DPCS 2.1.0. It begins with the MIT-style AMD copyright/license block and opens the include guard `_dpcs_2_1_0_SH_MASK_HEADER`, but the requested range ends before the guard is closed.

The chunk contains only preprocessor definitions and address-block comments. There are no C functions, types, variables, includes, or executable statements. The public API exposed by this chunk is a large set of `#define` constants naming register field shifts and masks for DisplayPort/USB-C related DPCS transmitter blocks.

Visible address blocks:

- `dpcssys_dpcs0_dpcstx0_dispdec` at lines 25-99.
- `dpcssys_dpcs0_rdpcstx0_dispdec` at lines 102-694.
- `dpcssys_dpcssys_cr0_dispdec` at lines 698-703.
- `dpcssys_dpcs0_dpcstx1_dispdec` at lines 707-780.
- `dpcssys_dpcs0_rdpcstx1_dispdec` at lines 783-1375.
- `dpcssys_dpcssys_cr1_dispdec` at lines 1379-1384.
- `dpcssys_dpcs0_dpcstx2_dispdec` at lines 1388-1461.
- `dpcssys_dpcs0_rdpcstx2_dispdec` at lines 1464-2056.
- `dpcssys_dpcssys_cr2_dispdec` at lines 2060-2065.
- `dpcssys_dpcs0_dpcstx3_dispdec` at lines 2069-2142.
- `dpcssys_dpcs0_rdpcstx3_dispdec` begins at line 2145 and continues beyond this chunk; this chunk stops inside `RDPCSTX3_RDPCSTX_PHY_CNTL3` masks.

## Macro API Surface

Each field is represented by a pair of macros:

- `<register>__<field>__SHIFT` gives the bit offset.
- `<register>__<field>_MASK` gives the unshifted 32-bit register mask, using `L`-suffixed hexadecimal literals.

The API is intended for existing AMDGPU register helpers that combine symbolic register addresses from companion headers with symbolic field masks/shifts from this header. Typical consumers would use these macros to compose read-modify-write values, extract status bits, or define `REG_FIELD` tables. This file itself does not define register addresses; it only defines field positions.

The naming also creates families:

- `DPCSTXn_DPCSTX_*` macros for the base DPCS transmitter programming interface.
- `RDPCSTXn_RDPCSTX_*` macros for the retimed/remote DPCS transmitter, PHY, SRAM, debug, DPALT, and fuse fields.
- `DPCSSYS_CRn_DPCSSYS_CR_*` macros for common CR address/data windows.

## Register Families and State

### `DPCSTX0` through `DPCSTX3`

Each visible `DPCSTXn` block defines the same small transmitter control surface:

- `DPCSTX_TX_CLOCK_CNTL` gates and enables symbol clocks with status bits for `DPCS_SYMCLK_CLOCK_ON` and `DPCS_SYMCLK_DIV2_CLOCK_ON`.
- `DPCSTX_TX_CNTL` exposes PLL update request/pending bits, data swap/order inversion, FIFO enable/start, FIFO read start delay, and transmitter soft reset.
- `DPCSTX_CBUS_CNTL` contains CBUS write command delay and CBUS soft reset.
- `DPCSTX_INTERRUPT_CNTL` exposes register FIFO overflow, per-lane TX FIFO error status, error clear bits, and interrupt masks.
- `DPCSTX_PLL_UPDATE_ADDR` and `DPCSTX_PLL_UPDATE_DATA` form an indirect PLL update interface.
- `DPCSTX_DEBUG_CONFIG` controls debug enable, clock/source selection, CBUS debug disable, and indexed test/debug write.

The `DPCSTX0`, `DPCSTX1`, `DPCSTX2`, and `DPCSTX3` macro sets are structurally identical in this chunk. This implies instance-indexed hardware blocks rather than distinct logic per instance.

### `RDPCSTX0` through `RDPCSTX2`

The first three `RDPCSTXn` blocks are complete in this chunk and repeat the same field layout:

- Core control: `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, `RDPCSTX_PLL_UPDATE_DATA`, `RDPCS_TX_CR_ADDR`, `RDPCS_TX_CR_DATA`, `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_SCRATCH`, `RDPCSTX_SPARE`, and `RDPCSTX_CNTL2`.
- DPALT controls: `RDPCSTX_DMCU_DPALT_DIS_BLOCK_REG`, `RDPCSTX_DMCU_DPALT_PHY_CNTL3`, `RDPCSTX_DMCU_DPALT_PHY_CNTL6`, and `RDPCSTX_DPALT_CONTROL_REG`.
- Debug controls: `RDPCSTX_DEBUG_CONFIG` and `RDPCSTX_DEBUG_CONFIG2`.
- PHY controls: `RDPCSTX_PHY_CNTL0` through `RDPCSTX_PHY_CNTL17`, plus `RDPCSTX_PHY_FUSE0` through `RDPCSTX_PHY_FUSE3` and `RDPCSTX_PHY_RX_LD_VAL`.

Important state categories visible in these fields:

- Reset state: CBUS, SRAM, TX, PHY, TCA PHY/APB, per-lane DP TX reset, DP power-gate reset, and soft reset controls.
- Clock state: external reference clock, symbol-clock-div2 per-lane enables, SRAM clock, OCLA clock, reference clock detection, DP reference clock enable/request, and MPLLB clock/divider state.
- FIFO state: TX FIFO lane enables, global FIFO enable/start, read start delay, FIFO error status, and CR convert FIFO empty/full.
- Interrupt state: register FIFO overflow, DPALT disable/4-lane toggle, per-lane TX FIFO error, clear bits, and mask bits.
- PHY lane state: per-lane reset, disable, clock-ready, data-enable, request/ack handshake, termination, inversion, equalization bypass, high-power protection, low-power detect, rate, width, receiver-detect request/result, P-state, and MPLL enable.
- PLL/MPLL state: fractional denominator/quotient/remainder, SSC peak/step/up-spread, multiplier/divider controls, SSC enable, force enable, calibration force, fractional enable, and PMIX enable.
- Fuse/calibration state: per-lane EQ main/pre/post, MPLLB V2I/frequency/charge pump values, RX VREF, DCO finetune/range, TX VBOOST, and RX load values.
- Debug/trace state: async debug selection, test clock selection, CR debug counters, OCLA source selection, generic in/out PHY buses.

### `RDPCSTX3`

The `RDPCSTX3` block starts at line 2145 and is incomplete in this chunk. Visible portions cover:

- Core control, clocks, interrupts, PLL update data, CR address/data, SRAM control, scratch/spare, FIFO status, DPALT disable block, and debug config.
- PHY controls `PHY_CNTL0`, `PHY_CNTL1`, `PHY_CNTL2`, and the start of `PHY_CNTL3`.
- Line 2384 stops at `RDPCSTX3_RDPCSTX_PHY_CNTL3__RDPCS_PHY_DP_TX1_RESET_MASK`, so remaining masks for lane 1, lane 2, lane 3, and later `RDPCSTX3` PHY/fuse/DPALT/debug registers are outside this chunk.

### `DPCSSYS_CR0` through `DPCSSYS_CR2`

The CR windows provide only:

- `DPCSSYS_CRn_DPCSSYS_CR_ADDR__RDPCS_TX_CR_ADDR` as a 16-bit field.
- `DPCSSYS_CRn_DPCSSYS_CR_DATA__RDPCS_TX_CR_DATA` as a 16-bit field.

These appear to mirror or centralize access to `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA` for each instance.

## Inferred Control Flow

There is no direct code flow in the chunk, but the field layout implies the order expected by driver code:

1. Assert or release reset bits in `DPCSTX*_DPCSTX_TX_CNTL`, `DPCSTX*_DPCSTX_CBUS_CNTL`, and `RDPCSTX*_RDPCSTX_CNTL`/`PHY_CNTL0`.
2. Enable required clocks through `DPCSTX*_DPCSTX_TX_CLOCK_CNTL` and `RDPCSTX*_RDPCSTX_CLOCK_CNTL`; poll corresponding `*_CLOCK_ON`, `*_CLK_RDY`, or `*_STABLE` status bits.
3. Configure PLL/MPLL fields through direct PHY control registers and the indirect PLL/CR address/data windows.
4. Configure per-lane PHY state, including lane power, reset, rate, width, termination, inversion, equalization, and request/ack handshakes.
5. Enable per-lane and global FIFOs, then start the FIFO and monitor error/overflow status.
6. Clear and mask interrupt/status bits using the `*_CLR` and `*_MASK` fields.
7. Optionally set DPALT ownership/blocking and debug/OCLA controls.

These are inferred hardware-programming stages from the register names only; this header does not encode sequencing constraints.

## Dependencies

This chunk depends on external code and headers for all behavior:

- Companion ASIC register offset headers must define the register addresses that pair with these `_SHIFT` and `_MASK` macros.
- AMDGPU/DC register-access helpers are expected to consume these constants for MMIO/indirect register programming.
- Hardware documentation or generated register databases define the authoritative meaning of each bitfield.
- The rest of this header after line 2384 is required to complete the include guard and the remaining `RDPCSTX3`/later instance definitions.

No local includes are present in this range, and no symbols from other headers are referenced directly.

## Risks and Edge Cases

- The file is generated-style data with high repetition. Manual edits risk instance skew, especially where `DPCSTX0/1/2/3` and `RDPCSTX0/1/2/3` should stay layout-identical.
- Several field names contain `MASK_MASK` because the hardware field itself is named `*_MASK`. This is intentional but easy for humans or scripts to misread.
- Some fields are status or handshake bits while others are controls, but the macros do not encode access type, volatility, write-one-to-clear behavior, or polling requirements.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` depend on consumers using appropriate unsigned 32-bit arithmetic when composing values.
- The chunk boundary cuts through `RDPCSTX3_RDPCSTX_PHY_CNTL3`; treating this chunk as a standalone header would be invalid because it lacks the remainder of that register's masks and the final `#endif`.
- The `RDPCSTX*_RDPCSTX_PLL_UPDATE_DATA` field is only a 1-bit mask, while `DPCSTX*_DPCSTX_PLL_UPDATE_DATA` is 32 bits. This asymmetry may be intentional hardware design, but it is a visible point to verify against companion address/register documentation before assuming equivalent PLL-update semantics.
- DPALT fields include driver access blocking and DMCU force/block controls. Incorrect programming could race firmware or alternate-mode ownership; sequencing must be validated in consuming driver code.

## Unresolved Cross-Chunk References

- Lines after 2384 complete `RDPCSTX3_RDPCSTX_PHY_CNTL3` and define subsequent `RDPCSTX3` PHY control, fuse, DPALT, and debug fields.
- The final include guard close is outside this chunk.
- Register address definitions for all names in this chunk are not present here and must be found in companion ASIC register headers.
- Actual driver call sites that use these masks are outside this file; they are needed to confirm field access modes, polling timeouts, and firmware/DPALT ownership sequencing.
- Later chunks may contain `DPCSTX4`, `RDPCSTX4`, or additional CR blocks; this chunk establishes a repeated pattern but does not prove the full instance count.


### chunk_9ec28c4a6c5d_0002 lines 2385-3430

# Chunk Research: chunk_9ec28c4a6c5d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`
Line range: 2385-3430

## Scope

This chunk is the closing slice of the generated DPCS 2.1.0 shift/mask header used by AMD DCN 2.1 display link-encoder code. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts mid-register at the remaining `RDPCSTX3_RDPCSTX_PHY_CNTL3` mask lines for DP TX1-TX3 control bits, then covers the rest of the RDPCSTX3 register-field definitions, the CR3 indirect address/data fields, the full DPCSTX4/RDPCSTX4 field set, the CR4 indirect address/data fields, and the file's closing `#endif`.

Visible address-block headings include `dpcssys_dpcssys_cr3_dispdec`, `dpcssys_dpcs0_dpcstx4_dispdec`, `dpcssys_dpcs0_rdpcstx4_dispdec`, and `dpcssys_dpcssys_cr4_dispdec`.

## APIs And Data Defined

- The public API surface is 959 `#define` constants: 471 `__SHIFT` constants and 488 `_MASK` constants.
- Macro names follow the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift constants encode bit positions. Mask constants encode the corresponding field bit ranges, usually as 32-bit hex values with an `L` suffix.
- The chunk exposes field definitions for RDPCSTX instance 3 and 4 plus DPCSTX4 and DPCSSYS CR3/CR4 register access fields. Token-pasting consumers rely on the exact register and field names.

Major visible register families include:

- `RDPCSTX3_RDPCSTX_PHY_CNTL3` tail masks for lane reset, disable, clock-ready, data-enable, request, and acknowledge bits.
- `RDPCSTX3_RDPCSTX_PHY_CNTL4` through `PHY_CNTL17`, covering per-lane termination/inversion, lane rate/width, DETRX request/result, lane P-state, MPLL enable, DP-alt-mode state, DP reference clock control, MPLLB fractional/SSC/divider/calibration controls, voltage-regulator bypass, generic bus fields, and OCLA debug mux selection.
- `RDPCSTX3_RDPCSTX_PHY_FUSE0` through `PHY_FUSE3`, covering lane EQ main/pre/post values, MPLLB analog trim fields, RX VREF, DCO tuning, VBOOST, and related PHY fuse fields.
- `RDPCSTX3_RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `CNTL6`, which mirror DP-alt-mode lane and PHY-control handshakes as reserved DMCU-facing fields.
- `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG`, with allow/block driver access and spare fields.
- `DPCSSYS_CR3_DPCSSYS_CR_ADDR` and `DPCSSYS_CR3_DPCSSYS_CR_DATA`, both exposing 16-bit CR address/data fields.
- `DPCSTX4_DPCSTX_*`, covering TX clock gating, TX FIFO/PLL update controls, CBUS delay/reset, interrupt status/masks/clears, PLL update address/data, and debug configuration.
- `RDPCSTX4_RDPCSTX_*`, repeating the RDPCS control, clock, interrupt, PLL update, CR, SRAM, scratch/spare, PHY, fuse, DMCU DP-alt, DP-alt access-control, generic bus, and debug field definitions for instance 4.
- `DPCSSYS_CR4_DPCSSYS_CR_ADDR` and `DPCSSYS_CR4_DPCSSYS_CR_DATA`, again exposing 16-bit CR address/data fields.

## Control Flow

There is no runtime control flow in this chunk. These constants influence execution only when included by C code that expands register-table and field-table macros.

The typical consuming flow is:

1. `dcn21_resource.c` includes `dpcs_2_1_0_offset.h` and this `dpcs_2_1_0_sh_mask.h`.
2. DCN 2.x link-encoder macros such as `DPCS_DCN21_REG_LIST(id)` and `DPCS_DCN21_MASK_SH_LIST(mask_sh)` paste register and field tokens into offset, shift, and mask names.
3. Static register, shift, and mask tables are initialized for link encoders.
4. Runtime helpers such as `REG_GET` and `REG_UPDATE` use those tables to read or write DPCS/RDPCS MMIO fields.

Visible consumers in this tree include `dcn21_resource.c`, `dcn21_link_encoder.h`, and `dcn21_link_encoder.c`. For example, DP USB-C acquire/release logic reads or updates `RDPCSTX_PHY_CNTL6` fields such as `RDPCS_PHY_DPALT_DISABLE`, `RDPCS_PHY_DPALT_DISABLE_ACK`, and `RDPCS_PHY_DP_REF_CLK_EN`, which are defined for instance-specific register names in this header.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to address and update hardware bitfields.
- Hardware state reached through consumers includes DP lane reset/disable/ready/request/ack handshakes, lane width and rate, TX FIFO setup, symbol/reference clocks, DP-alt-mode ownership, MPLLB programming, spread-spectrum clocking, PHY fuse trim fields, CR indirect access, DMCU DP-alt coordination, SRAM/init controls, interrupt masks/status, and debug mux selection.
- Per-lane fields are packed regularly across 32-bit registers. Many TX0, TX1, TX2, and TX3 fields repeat in byte-sized lanes or 4-bit/6-bit groupings; incorrect shifts or masks can corrupt adjacent lanes.
- Instance suffixes are part of the hardware address contract. `RDPCSTX3_*` and `RDPCSTX4_*` generally expose the same logical fields for different transmitter instances, while `DPCSTX4_*` covers the non-RDPCS side of instance 4.

## Dependencies

- Direct include dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c` includes this header and the matching `dpcs_2_1_0_offset.h`.
- Offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_offset.h` supplies the register offsets paired with these field masks/shifts.
- Macro consumer dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.h` extends DCN2 DPCS register and mask/shift lists with DCN2.1-specific RDPCS fields such as PHY fuse trims, DP-alt controls, and PHY control 15.
- Runtime dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.c` uses register helpers over the tables built from these constants.
- Shared field-list dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h` declares many generic DPCS/RDPCS field table members consumed by DCN2/DCN2.1 macro expansions.
- Related generated DPCS headers for nearby revisions, such as `dpcs_2_0_0_sh_mask.h`, `dpcs_2_0_3_sh_mask.h`, `dpcs_3_0_0_sh_mask.h`, and later DPCS 4.x headers, are comparison points but not substitutes for this ASIC-specific contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can compile cleanly but update the wrong hardware bit or adjacent lane.
- Shift/mask pairing must remain exact. Token-pasting consumers expect both `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` for fields they list.
- The requested range starts in the middle of `RDPCSTX3_RDPCSTX_PHY_CNTL3`; earlier shifts and masks for TX0 and TX1 reset are outside this chunk. Chunk-local completeness checks must account for that boundary.
- The requested range ends at the header's closing `#endif`, so this slice is not a standalone header despite being the final source chunk.
- Repeated instance blocks are intentionally similar. Copy/paste or regeneration errors that mix `RDPCSTX3` and `RDPCSTX4` names can preserve field names and numeric masks while targeting the wrong transmitter instance.
- Several fields encode handshakes rather than pure configuration, including request/ack, disable/disable-ack, clock-ready, PLL update pending, interrupt clear, and driver-access blocked bits. Incorrect use by consumers can hang waits, lose interrupts, or transfer DP-alt ownership incorrectly.
- `*_RESERVED` DMCU DP-alt fields are still exported masks/shifts. Their reserved names should not be treated as permission to repurpose them without hardware documentation.
- Fields named with `MASK` as part of the hardware field, such as `DPCS_REG_FIFO_ERROR_MASK`, produce generated macro names ending in `_MASK_MASK`; validators must not mistake these for malformed names.

## Unresolved Cross-Chunk References

- Lines before 2385 contain the beginning of `RDPCSTX3_RDPCSTX_PHY_CNTL3` and the earlier DPCSTX/RDPCSTX instances. Full per-file analysis is needed to verify all instance 3 pairs and compare instance regularity.
- Runtime field-table expansion depends on macro definitions outside this chunk, including `LE_SF`, `SRI`, `DPCS_DCN2_MASK_SH_LIST`, and `DPCS_DCN2_REG_LIST`.
- Register offsets and base-index information are outside this chunk in `dpcs_2_1_0_offset.h`; this chunk alone cannot resolve absolute MMIO addresses.
- Hardware semantics for reserved bits, fuse trim encodings, lane rate/width enumerations, MPLLB divider values, and DP-alt ownership timing require external ASIC documentation or consuming code behavior.
- The authoritative generator or register database for `dpcs_2_1_0_sh_mask.h` is not visible here, so the source of repeated patterns, gaps, and per-revision differences remains external.

