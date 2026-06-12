# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_42e6fed7a3f0_0001: lines 1-2377
- chunk_9d5571f88327_0002: lines 2378-3574

## Synthesized Findings

### chunk_42e6fed7a3f0_0001 lines 1-2377

# Chunk Research: chunk_42e6fed7a3f0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h`  
Line range: 1-2377

## Scope and Role

This chunk is the first 2377 lines of an AMD DCN/DPCS 3.0.0 register shift-and-mask header. It is generated-style preprocessor data, not executable C code. The file exposes bit positions and masks for DPCS transmitter, RDPCS transmitter/PHY, and DPCSSYS CR bridge registers used by AMDGPU display code when building register field tables.

The visible range covers the MIT/SPDX header, the include guard, complete register field definitions for transmitter instances 0, 1, and 2, and most of transmitter instance 3. The chunk ends inside the `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` definition: line 2377 contains only `RDPCS_ALLOW_DRIVER_ACCESS__SHIFT`; the remaining fields for that register begin after this chunk.

Within lines 1-2377 there are 2170 `#define` entries: one include-guard macro, 1085 `__SHIFT` constants, and 1084 `_MASK` constants. The shift/mask mismatch is caused by the chunk boundary cutting before the masks for `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG`.

## Visible APIs and Register Surface

- Header API shape: macros are named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers typically pass these through AMD display register-helper macros such as `SE_SF`, `LE_SF`, `REG_GET`, and `REG_UPDATE`.
- `dpcssys_dpcs0_dpcstx0_dispdec`, `dpcstx1`, `dpcstx2`, and `dpcstx3` blocks define the DPCS transmitter-side fields for `DPCSTX*_DPCSTX_TX_CLOCK_CNTL`, `DPCSTX_TX_CNTL`, `DPCSTX_CBUS_CNTL`, `DPCSTX_INTERRUPT_CNTL`, `DPCSTX_PLL_UPDATE_ADDR`, and `DPCSTX_PLL_UPDATE_DATA`. Instance 0 additionally has `DPCSTX0_DPCSTX_DEBUG_CONFIG`.
- The DPCSTX fields cover symbol-clock gating/enables/status, PLL update request/pending and address/data payload, 10-bit data swap/order inversion, 18-bit order inversion, FIFO enable/start/read delay, soft reset, CBUS command delay/reset, and interrupt/fifo error status, clear, and mask bits.
- `dpcssys_dpcs0_rdpcstx0_dispdec`, `rdpcstx1`, `rdpcstx2`, and `rdpcstx3` blocks define RDPCS-side control, clock, interrupt, PLL update, CR address/data, SRAM, scratch/spare, PHY, fuse, DP Alt Mode, and reserved DMCU DPALT fields.
- Common RDPCS control fields include CBUS/SRAM/TX soft reset, per-lane TX FIFO enables, FIFO start, data mode select, FIFO read start delay, DPALT block status, CR register block enable, and non-DPALT register block enable.
- RDPCS clock fields expose external reference clock enable, per-lane TX clock enables, aggregate TX clock gate/enable/status, SRAM clock gate/enable/status, and SRAM clock bypass.
- RDPCS interrupt fields expose register FIFO overflow, DPALT disable/4-lane toggles, per-lane FIFO errors, clear bits, and interrupt mask bits.
- PHY control registers `PHY_CNTL0` through `PHY_CNTL14` cover reset and APB reset controls, test powerdown, HDMI mode, reference range/detect, TX vboost level, RTUNE handshake, SRAM init/load/bypass, PHY power gating and stable status, lane loopback, per-lane TX reset/disable/clock-ready/data-enable/request/ack, lane termination/inversion/equalization-bypass/HP protection, per-lane low-power/rate/width/receiver-detect fields, per-lane power state/MPLL enable, DPALT mode/disable/ack, DP reference clock controls, MPLLB fractional-N and spread-spectrum parameters, multipliers/dividers, clock state, force/calibration, and FRACN/PMIX enables.
- PHY fuse registers `PHY_FUSE0` through `PHY_FUSE3` expose per-lane EQ main/pre/post values and selected PLL/DCO calibration fields such as `MPLLB_V2I`, `MPLLB_FREQ_VCO`, `MPLLB_CP_INT`, `MPLLB_CP_PROP`, `DCO_FINETUNE`, and `DCO_RANGE`.
- `RDPCSTX*_RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `DMCU_DPALT_PHY_CNTL6` mirror selected PHY control fields with `_RESERVED` names, indicating firmware/DMCU ownership or save/restore shadows for DP Alt Mode related state.
- `RDPCSTX*_RDPCSTX_DPALT_CONTROL_REG` exposes driver/DMCU access arbitration fields: `RDPCS_ALLOW_DRIVER_ACCESS`, `RDPCS_DRIVER_ACCESS_BLOCKED`, and `RDPCS_DPALT_CONTROL_SPARE`. In this chunk the full register is complete for instances 0-2 and incomplete for instance 3.
- `dpcssys_dpcssys_cr0_dispdec`, `cr1`, and `cr2` provide `DPCSSYS_CR*_DPCSSYS_CR_ADDR` and `DPCSSYS_CR*_DPCSSYS_CR_DATA` fields for indirect CR address/data access. `cr3` starts after this chunk.

## Control Flow

There is no runtime control flow in this header. The functional flow is created by including C files that pair these masks with the matching offset header:

1. A display component includes `dpcs/dpcs_3_0_0_offset.h` and `dpcs/dpcs_3_0_0_sh_mask.h`.
2. Local table macros map hardware register names to offsets and field names to shift/mask constants.
3. Register helper code uses the constants to pack or extract bitfields from MMIO register values.
4. Hardware-visible behavior depends on the sequence in the consuming driver code: clock enables are polled through status bits, reset bits gate PHY/CBUS/SRAM state, interrupt clear bits acknowledge events, and PLL/PHY programming fields control link bring-up and DP Alt Mode transitions.

The visible constants are therefore declarative, but many encode handshake or ordering-sensitive hardware protocols. Examples include update-request/update-pending pairs, request/ack fields for PHY TX lanes, stable/status fields for power domains and clocks, interrupt clear/mask pairs, and DPALT disable/ack/access-blocked fields.

## State Encoded in the Chunk

- The chunk encodes a 32-bit register layout model. Masks use `L`-suffixed hexadecimal constants and shifts are hexadecimal bit positions.
- Per-instance state is mostly replicated across DPCSTX/RDPCSTX instances 0-3. The replicated names make the register instance part of the macro name rather than a runtime parameter.
- Per-lane state is packed in repeated bit groups for TX lanes 0-3. For example, `PHY_CNTL3` uses byte-aligned groups for reset/disable/clock-ready/data-enable/request/ack fields, and `PHY_CNTL5` uses byte-aligned groups for low-power, rate, width, receiver-detect request, and receiver-detect result fields.
- Several fields are read/status oriented (`*_CLOCK_ON`, `*_STABLE`, `*_ACK`, `*_RESULT`, `*_PENDING`, `*_OVERFLOW`, `*_ERROR`, `*_BLOCKED`), while others are write/control oriented (`*_EN`, `*_RESET`, `*_CLR`, `*_MASK`, `*_REQ`, `*_FORCE`, `*_BYPASS`, `*_DISABLE`). The header does not itself declare access permissions, so consumers must know hardware semantics.
- The include guard `_dpcs_3_0_0_SH_MASK_HEADER` starts in this chunk, but the closing `#endif` is outside the chunk.

## Dependencies and Consumers

- This header depends on the matching register-offset file `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_offset.h`; masks alone do not identify MMIO addresses or base indices.
- It is included by DCN 3.0 display components such as `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c`, and DCN30 GPIO factory/translate code.
- The actual field-table construction depends on AMD display helper macros in nearby display headers and sources. For example, later DCN link-encoder code uses `RDPCSTX_PHY_CNTL6` fields such as `RDPCS_PHY_DPALT_DISABLE` through `REG_GET`/`REG_UPDATE` patterns; this header provides the version-specific field constants for DCN 3.0.0 consumers.
- Comparable generated headers exist for adjacent DPCS versions (`dpcs_2_0_0_sh_mask.h`, `dpcs_2_1_0_sh_mask.h`, `dpcs_3_0_3_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and others). They are not interchangeable because field presence and bit positions can differ by ASIC generation.
- The register names in this chunk must stay aligned with offset-header names such as `mmRDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` and their base-index macros. A field macro without a matching register offset cannot be used by the standard register-list macros.

## Risks and Invariants

- Generated register headers are high-risk to edit manually. A one-bit shift or mask error can silently program the wrong hardware field, break display link training, mis-handle interrupts, or disturb PHY power/PLL sequencing.
- Macros with `_MASK_MASK` in their names are intentional for fields whose hardware field name ends in `_MASK`, such as `DPCS_TX_FIFO_ERROR_MASK`; they should not be normalized by string cleanup.
- Status, clear, enable, and mask fields share similar names but often have different access semantics. Treating a clear bit as a persistent control bit, or treating a status bit as writable, can cause lost interrupts or broken handshakes.
- The repeated instance layout invites copy/paste mistakes. Most instance 0-3 definitions are structurally identical, but instance 0 has `DPCSTX0_DPCSTX_DEBUG_CONFIG` visible in this chunk while later DPCSTX instances in the visible range do not.
- The chunk boundary leaves `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` incomplete. Any automated consumer or report merge must include line 2378 and later before concluding that instance 3 has only `RDPCS_ALLOW_DRIVER_ACCESS`.
- Because the header is included by multiple DCN30 subsystems, changing a shared field can affect IRQ handling, clock management, resource construction, GPIO mapping, and link-encoder behavior even if only one local use site appears obvious.
- The constants are ASIC-version-specific. Borrowing a same-named field value from another DPCS version can compile while programming the wrong bit layout on DCN 3.0.0 hardware.

## Unresolved Cross-Chunk References

- Lines 2378 onward complete `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` with `RDPCS_DRIVER_ACCESS_BLOCKED`, `RDPCS_DPALT_CONTROL_SPARE`, and all three masks.
- Later lines define `dpcssys_dpcssys_cr3_dispdec` and additional transmitter/RDPCS instances beginning with `DPCSTX4`, so this chunk does not cover the full DPCS 3.0.0 register surface.
- The closing include-guard `#endif` is outside this chunk.
- The source chunk does not show offset values, base indices, register table macros, or runtime users. Full behavior requires correlating this mask header with `dpcs_3_0_0_offset.h` and the DCN30 display code that includes both headers.


### chunk_9d5571f88327_0002 lines 2378-3574

# Chunk Research: chunk_9d5571f88327_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h`
Line range: 2378-3574

## Scope

This chunk is the tail of a generated AMD DPCS 3.0.0 register shift/mask header. It contains preprocessor-only register field definitions for the later DisplayPort/USB-C physical transmitter register banks and ends the file with the header guard `#endif`.

The chunk starts inside the final register of the preceding `RDPCSTX3` bank, then defines complete CR3, DPCSTX4/RDPCSTX4, CR4, and DPCSTX5/RDPCSTX5 field macro families. There are no functions, types, storage objects, inline helpers, or executable control paths in this line range.

## APIs And Macro Surface

The exported surface is a set of `#define` constants. Each field generally has a `__SHIFT` macro giving the bit position and a `_MASK` macro giving the already-shifted field mask. Driver code can use these constants with AMDGPU register read/write helpers from other headers and source files.

This chunk contributes 1093 macro definitions across six visible address blocks:

- `dpcssys_dpcssys_cr3_dispdec`: `DPCSSYS_CR3_DPCSSYS_CR_ADDR` and `DPCSSYS_CR3_DPCSSYS_CR_DATA`, exposing 16-bit CR address/data fields.
- `dpcssys_dpcs0_dpcstx4_dispdec`: `DPCSTX4_DPCSTX_*` transmitter-side control, clock, CBUS, interrupt, and PLL update fields.
- `dpcssys_dpcs0_rdpcstx4_dispdec`: `RDPCSTX4_*` replicated DP/PHY-side control, clock, interrupt, SRAM, scratch/spare, PHY tuning, fuse, DMCU DP-alt, and driver-access fields.
- `dpcssys_dpcssys_cr4_dispdec`: `DPCSSYS_CR4_DPCSSYS_CR_ADDR` and `DPCSSYS_CR4_DPCSSYS_CR_DATA`, again exposing 16-bit CR address/data fields.
- `dpcssys_dpcs0_dpcstx5_dispdec`: `DPCSTX5_DPCSTX_*` equivalents of the DPCSTX4 transmitter-side register fields.
- `dpcssys_dpcs0_rdpcstx5_dispdec`: `RDPCSTX5_*` equivalents of the RDPCSTX4 PHY/register/control fields.

The first visible lines also finish `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG`, defining `RDPCS_ALLOW_DRIVER_ACCESS`, `RDPCS_DRIVER_ACCESS_BLOCKED`, and `RDPCS_DPALT_CONTROL_SPARE` mask values after their shifts were partly defined just above this chunk.

## Register Field Groups

The `DPCSTX4` and `DPCSTX5` groups define the non-RDPCS transmitter controls:

- `DPCSTX_TX_CLOCK_CNTL` fields for symbol clock gating/enabling/status and LDPCS transmit clock status.
- `DPCSTX_TX_CNTL` fields for PLL update request/pending, 10-bit and 18-bit data ordering/swap, FIFO enable/start, FIFO read-start delay, and soft reset.
- `DPCSTX_CBUS_CNTL` fields for CBUS write-command delay and soft reset.
- `DPCSTX_INTERRUPT_CNTL` fields for register FIFO overflow/error clearing/masking and per-lane TX FIFO error status/masking.
- `DPCSTX_PLL_UPDATE_ADDR` and `DPCSTX_PLL_UPDATE_DATA` fields for PLL update programming.

The `RDPCSTX4` and `RDPCSTX5` groups define the larger RDPCS/PHY-facing register surface:

- Core control fields cover CBUS/SRAM/TX soft resets, four TX FIFO lane enables, aggregate FIFO enable/start, data mode select, FIFO read delay, DP-alt block status, and CR/non-DP-alt register block enables.
- Clock fields cover external reference clock enable, per-lane TX clock enables, aggregate TX clock gate/enable/status, SRAM clock gate/enable/status, and SRAM clock bypass.
- Interrupt fields cover register FIFO overflow, DP-alt disable and 4-lane toggle status/clear/mask bits, per-lane TX FIFO errors, and register/TX error clear and mask bits.
- CR, SRAM, scratch, spare, and `CNTL2` fields expose CR address/data access, memory power controls, scratch/spare registers, and DP-alt disable acknowledgements.
- `RDPCSTX_PHY_CNTL0` through `RDPCSTX_PHY_CNTL14` expose low-level DP/HDMI PHY lane, MPLL, VCO, SSC, calibration, divider, and pixel/reference clock programming fields.
- `RDPCSTX_PHY_FUSE0` through `RDPCSTX_PHY_FUSE3` expose fused EQ and PLL/DCO tuning fields for lanes 0-3.
- `RDPCSTX_PHY_RX_LD_VAL` exposes RX reference/VCO load values.
- `RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `RDPCSTX_DMCU_DPALT_PHY_CNTL6` expose reserved DMCU DP-alt handoff/status fields for per-lane reset, disable, clock-ready, data-enable, request, acknowledgement, P-state, MPLL-enable, DP4, disable, disable-ack, and reference-clock signals.
- `RDPCSTX_DPALT_CONTROL_REG` exposes driver access allow/block status and spare DP-alt control bits.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is normal C preprocessing: if the file's header guard was not already defined by earlier lines, these macros become visible to the including translation unit. The final `#endif` at line 3574 closes the guard opened near the top of the file.

Semantically, control flow is deferred to consumers. Downstream AMD display code chooses registers and uses each `__SHIFT`/`_MASK` pair to compose bitfield values or isolate status fields from MMIO reads. This chunk itself does not choose sequencing for PLL updates, resets, FIFO starts, DP-alt transitions, or PHY programming.

## State And Data Effects

This chunk introduces preprocessor names only. It does not allocate memory, emit executable instructions, touch MMIO, mutate global variables, or define any C data structures.

The effective state described by the macros is hardware state in DPCS transmitter instances 4 and 5 and their RDPCS PHY/register banks. Important state categories visible here include:

- clock gate/enable/status bits for symbol, TX, SRAM, and external reference clocks;
- reset controls for TX, CBUS, SRAM, PHY lane, and DP-alt paths;
- FIFO enable/start/status/error bits for four TX lanes;
- PLL/MPLL, divider, SSC, VCO, calibration, and HDMI/DP PHY tuning fields;
- fuse-derived equalization and analog tuning values;
- DMCU/driver arbitration fields around DP-alt access and block status.

## Dependencies

The chunk depends on the opening header guard and license/provenance lines from earlier in the file. The macro naming convention is also coupled to matching DPCS 3.0.0 register address definitions, typically provided by companion AMDGPU ASIC register headers rather than this `_sh_mask.h` file.

Consumer code must supply the actual register access machinery: MMIO read/write helpers, field prepare/extract helpers, register address constants, and ordering/locking rules for display hardware programming. This header only supplies bit offsets and masks.

The values are hardware-contract dependencies. Any change must match AMD's DPCS 3.0.0 register specification and the parallel lane-bank pattern established by earlier `DPCSTX0`-`DPCSTX3` and `RDPCSTX0`-`RDPCSTX3` definitions outside this chunk.

## Risks And Invariants

- The file is generated-style hardware data; hand edits risk silent register programming bugs.
- `__SHIFT` and `_MASK` definitions must remain paired and numerically consistent. A wrong mask can corrupt neighboring fields even when the shift is correct.
- Lane-bank repetition is an invariant. The DPCSTX4/RDPCSTX4 and DPCSTX5/RDPCSTX5 fields mirror earlier banks, so missing or divergent macros may break generic code that selects a bank by prefix/address.
- Many fields are multi-bit analog/PLL controls. Incorrect field widths for MPLL, SSC, VCO, divider, fuse, or EQ fields can cause link-training, clocking, or display-output failures that are hard to diagnose from software alone.
- Several macros intentionally end in names such as `..._MASK_MASK` because the hardware field itself is a mask bit. Consumers and code generators must treat this as a valid generated name, not as accidental duplication.
- The `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` definitions at the top are partial in this chunk. The complete context for the RDPCSTX3 register group is in the previous chunk.
- The final `#endif` means this chunk closes the full header guard. Any merge or generated-header rewrite must preserve that guard structure.

## Unresolved Cross-Chunk References

- Lines before 2378 contain the file header, guard opening, and all earlier DPCSTX/RDPCSTX banks. The current chunk relies on those definitions to establish the full repeated register-bank pattern.
- The visible `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` block begins before this chunk; only its trailing shift/mask definitions are visible here.
- Register address constants for these field masks are not in this chunk. They are expected in companion ASIC register headers and must be merged with this report for a complete per-file integration summary.
- Consumer code that programs these fields is outside this header. The ordering constraints for resets, PLL updates, FIFO start, DP-alt handoff, and DMCU/driver access arbitration cannot be inferred completely from the macro definitions alone.

