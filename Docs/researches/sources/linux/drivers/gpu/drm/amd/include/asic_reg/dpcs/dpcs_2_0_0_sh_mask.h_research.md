# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a75383271ec6_0001: lines 1-2379
- chunk_8e836bec1d82_0002: lines 2380-3912

## Synthesized Findings

### chunk_a75383271ec6_0001 lines 1-2379

# Chunk Research: chunk_a75383271ec6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`  
Line range: 1-2379

## Scope and Purpose

This chunk is the first 2379 lines of a generated AMDGPU ASIC register shift/mask header for DPCS 2.0.0. It begins with the MIT-style AMD copyright/license and the header guard `_dpcs_2_0_0_SH_MASK_HEADER`, then declares C preprocessor constants used by driver code to extract, compose, and update bitfields in DPCS and RDPCS hardware registers.

The chunk contains no functions, structs, enums, includes, inline helpers, or executable statements. Its public surface is entirely `#define` macros with names ending in `__SHIFT` or `_MASK`, grouped by commented hardware address blocks and register names. In this chunk there are 2162 `#define` statements: 1082 shift constants and 1079 mask constants by direct count, plus the header guard define.

## APIs and Exports

The exported API is a large set of preprocessor constants following this naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for that field, usually with an `L` suffix.

These macros are consumed indirectly by AMDGPU register access code, usually alongside companion register-address headers and common bitfield helpers such as shift/mask extraction or register update macros in the wider DRM/AMDGPU tree. This chunk itself does not define register addresses; it defines field positions and masks for addresses defined elsewhere.

Major exported groups visible in this chunk:

- `DPCSTX0_*`, `DPCSTX1_*`, `DPCSTX2_*`, and partial `DPCSTX3_*` display-port transmitter control fields.
- `RDPCSTX0_*`, `RDPCSTX1_*`, `RDPCSTX2_*`, and partial `RDPCSTX3_*` routed/retimer DPCS transmitter and PHY fields.
- `DPCSSYS_CR0_*`, `DPCSSYS_CR1_*`, and `DPCSSYS_CR2_*` CR address/data fields.

The repeated DPCSTX register families include:

- `DPCSTX_TX_CLOCK_CNTL`: symbol clock gating, enable, and clock-on status bits.
- `DPCSTX_TX_CNTL`: PLL update request/pending, data swap/order, FIFO enable/start/read delay, and TX soft reset fields.
- `DPCSTX_CBUS_CNTL`: CBUS write command delay and CBUS soft reset.
- `DPCSTX_INTERRUPT_CNTL`: register FIFO overflow/error clear, lane FIFO errors, TX error clear, and interrupt mask fields.
- `DPCSTX_PLL_UPDATE_ADDR` and `DPCSTX_PLL_UPDATE_DATA`: PLL update address/data fields.
- `DPCSTX_DEBUG_CONFIG`: debug enable, debug clock selection, CBUS disable, and test-debug write enable fields.

The repeated RDPCSTX register families include:

- `RDPCSTX_CNTL`: CBUS/SRAM reset, lane FIFO enables, FIFO start/read delay, CR/non-DPALT register block enable, DPALT block status, and TX soft reset.
- `RDPCSTX_CLOCK_CNTL`: external reference clock, per-lane and shared `SYMCLK_DIV2`, SRAM clock gating/enable/status, and SRAM clock bypass.
- `RDPCSTX_INTERRUPT_CONTROL`: register FIFO overflow, DPALT toggles, lane FIFO errors, clear bits, and mask bits.
- `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`: 16-bit CR register address/data fields.
- `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_MEM_POWER_CTRL`, and `RDPCSTX_MEM_POWER_CTRL2`: SRAM and memory power/fuse control fields.
- `RDPCSTX_DEBUG_CONFIG`: RDPCS debug selection and debug counter fields.
- `RDPCSTX_PHY_CNTL0` through `RDPCSTX_PHY_CNTL14`: PHY reset, HDMI mode, ref-range, tuning, lane reset/disable/ready/request/ack state, termination, inversion, rate/width/detect-RX, P-state/MPLL enable, DPALT state, reference-clock control, MPLLB fractional/SSC/divider/calibration controls.
- `RDPCSTX_PHY_FUSE0` through `RDPCSTX_PHY_FUSE3`: per-lane equalization fuses and PLL/DCO fuse fields.
- `RDPCSTX_PHY_RX_LD_VAL`: RX reference/VCO load values.
- `RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `RDPCSTX_DMCU_DPALT_PHY_CNTL6`: reserved DMCU/DPALT mirrors of lane PHY control fields.
- `RDPCSTX_DPALT_CONTROL_REG`: driver access permission/block status and spare DPALT control bits.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is compile-time text inclusion:

1. A C/C++ translation unit includes this header, directly or through AMDGPU ASIC register aggregation headers.
2. The preprocessor exposes the field macros under the header guard.
3. Driver code uses the macros to shift, mask, test, or update hardware register values.

The order is still meaningful for humans and generators: each address block groups macros for a register instance, and each register comment is followed by all visible `__SHIFT` macros and corresponding `_MASK` macros. The chunk repeats the same register-layout schema across DPCS transmitter instances 0, 1, 2, and the beginning of 3.

## State and Data Model

This file models hardware state as 32-bit register bitfields. Important state categories visible in this chunk:

- Clock state: symbol clock gating/enables/status, divided symbol clocks, external reference clock, SRAM clock enable/status, PLL/MPLL clock/divider controls.
- Reset state: TX soft reset, CBUS reset, SRAM reset, PHY reset, lane reset, DP power-gating reset.
- FIFO and data path state: FIFO lane enables, FIFO start/read delay, data swap/order inversion, lane data enable.
- Interrupt/error state: FIFO overflow, per-lane FIFO error, error clear bits, interrupt mask bits, DPALT toggle clear/mask bits.
- PHY lane state: four-lane reset/disable/clock-ready/data-enable/request/ack fields, lane termination, inversion, bypass equalization, high-protection, low-power detect, rate, width, detect-RX request/result.
- Power and fuse state: SRAM memory power controls, fuse RM/custom RM, life-min SRAM disable, PHY equalization fuses, MPLLB fuse controls, DCO tuning/range.
- DPALT/access state: alternate-DP lane state, disable/ack, driver access permission, access blocked status, DMCU reserved control mirrors.

The data model is repetitive by instance:

- DPCSTX0/RDPCSTX0 and CR0 are complete in this chunk.
- DPCSTX1/RDPCSTX1 and CR1 are complete in this chunk.
- DPCSTX2/RDPCSTX2 and CR2 are complete in this chunk.
- DPCSTX3 is complete for its simple DPCSTX block, but RDPCSTX3 is only partially present through the first mask of `RDPCSTX3_RDPCSTX_PHY_CNTL11`.

## Dependencies and Integration Points

Direct in-file dependencies are minimal: there are no `#include` directives and no references to types or functions. The header depends on consumers including it in a context where these macro names do not collide and where the companion DPCS register address definitions are available.

Likely external integration points:

- AMDGPU Display Core / DRM register access paths that program DPCS/RDPCS DisplayPort transmitter PHYs.
- Companion generated headers in the same `asic_reg/dpcs` family, especially register address headers for DPCS 2.0.0.
- Generic bitfield helper macros that expect a pair of `__SHIFT` and `_MASK` constants.
- Hardware documentation or generator inputs that define the authoritative register layout.

Because values are plain preprocessor constants, there is no compile-time type checking. Consumers must pass the matching register-address macro and field-mask macro together.

## Risks and Edge Cases

- Generated-header drift is the main risk. A wrong shift/mask silently produces incorrect MMIO bit operations and can affect clocks, resets, PHY bring-up, interrupts, or power state.
- Repeated layouts across instances make copy/paste or generator bugs hard to spot. Instance prefixes differ while most field names and values remain identical.
- Some fields have names ending in `MASK_MASK`, such as interrupt mask bitfields. This is consistent with a field named `..._MASK`, but it is visually easy to confuse with the macro suffix `_MASK`.
- The file provides masks but no field widths as named values; width is implied by the mask. Callers must avoid writing values wider than the masked field.
- Hardware status and control bits share naming patterns. For example `*_REQ`, `*_ACK`, `*_CLOCK_ON`, `*_RESULT`, and `*_STABLE` are status/handshake-like fields, while reset/enable fields are controls. The header does not encode access direction or volatility.
- `RDPCSTX3_RDPCSTX_PHY_CNTL11` is split by the chunk boundary. This chunk includes all shifts and only `RDPCS_PHY_DP_MPLLB_MULTIPLIER_MASK`; the remaining masks are outside this chunk.

## Unresolved Cross-Chunk References

- The header guard opened in this chunk is not closed within lines 1-2379. The final `#endif` is in a later chunk.
- Lines after 2379 continue `RDPCSTX3_RDPCSTX_PHY_CNTL11` with masks for `RDPCS_PHY_HDMI_MPLLB_HDMI_DIV`, `RDPCS_PHY_DP_REF_CLK_MPLLB_DIV`, and `RDPCS_PHY_HDMI_MPLLB_HDMI_PIXEL_CLK_DIV`.
- The rest of the RDPCSTX3 PHY block is outside this chunk, including `PHY_CNTL12`, `PHY_CNTL13`, `PHY_CNTL14`, PHY fuse registers, RX load values, DMCU DPALT reserved mirrors, and DPALT access control.
- Later chunks likely continue with additional DPCS/RDPCS instances or other DPCS system blocks beyond instance 3; whole-file research must confirm the complete instance set and whether any layouts diverge from the repeated schema summarized here.
- The companion address-definition header is not part of this chunk, so exact MMIO addresses and register offsets remain unresolved.


### chunk_8e836bec1d82_0002 lines 2380-3912

# Chunk Research: chunk_8e836bec1d82_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`  
Line range: 2380-3912

## Scope

This chunk is the tail portion of a generated AMD DPCS 2.0.0 register shift/mask header. It exports C preprocessor constants only; there are no functions, structs, inline helpers, runtime branches, or data allocations in this range. The visible API is a set of `#define` names following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with register addresses from companion `*_offset.h` or similar generated headers and with DRM/AMDGPU register read/write helpers to pack, mask, and decode hardware register fields.

The chunk contains 1397 visible `#define` entries. It starts in the middle of the `RDPCSTX3_RDPCSTX_PHY_CNTL11` register field list and ends with the header guard `#endif`.

## API Surface

The exported macros cover the following visible address/register groups:

- Partial `RDPCSTX3` PHY tail: `RDPCSTX3_RDPCSTX_PHY_CNTL11` through `PHY_CNTL14`, `PHY_FUSE0` through `PHY_FUSE3`, `PHY_RX_LD_VAL`, DMCU DPALT reserved controls, and `DPALT_CONTROL_REG`.
- `DPCSSYS_CR3` and `DPCSSYS_CR4`/`CR5` CR address/data ports: `DPCSSYS_CRn_DPCSSYS_CR_ADDR` and `DPCSSYS_CRn_DPCSSYS_CR_DATA`, each exposing 16-bit `RDPCS_TX_CR_ADDR` or `RDPCS_TX_CR_DATA` fields.
- `DPCSRX` receive-side controls for `dpcssys_dpcs0_dpcsrx_dispdec`: PHY reset, RX symbol clocks, RX lane/FIFO controls, CBUS timing/reset, register/RX FIFO error reporting, index-mode address/data access, and debug configuration.
- `DPCSTX4` non-RD transmitter controls for `dpcssys_dpcs0_dpcstx4_dispdec`: TX symbol clock, TX FIFO/data ordering/PLL update controls, CBUS reset/timing, interrupt status/masking, PLL update address/data, and debug config.
- `RDPCSTX4` transmitter/PHY controls for `dpcssys_dpcs0_rdpcstx4_dispdec`: reset, FIFO, register-block gating, clocks, interrupts, PLL update data, CR access, SRAM/memory power, scratch, DMCU DPALT block controls, debug, full PHY control, PHY fuse, RX load, DMCU DPALT reserved state, and driver-access control.
- `DPCSTX5` and `RDPCSTX5` equivalents for transmitter instance 5, mirroring the visible instance-4 register layout with `...4...` prefixes changed to `...5...`.

The `DPCSTX4` and `DPCSTX5` blocks expose identical field concepts: symbol clock gate/enable/on status, PLL update request/pending, data swap/order inversion, FIFO enable/start/delay, soft reset, CBUS write delay/reset, FIFO/register error bits, interrupt masks, PLL update address/data, and debug clock selection.

The `RDPCSTX4` and `RDPCSTX5` blocks are larger and expose PHY-facing fields:

- Global TX/RDPCS state: CBUS/SRAM/TX soft resets, per-lane FIFO enable, FIFO start/read delay, CR/non-DPALT register block enables, DPALT block status.
- Clock state: external refclk, per-lane `SYMCLK_DIV2` enables, shared div2 clock gate/enable/on, SRAM clock gate/enable/on, and SRAM clock bypass.
- Interrupt/error state: register FIFO overflow, DPALT disable/4-lane toggles, per-lane TX FIFO errors, clear bits, and masks.
- Memory/power state: SRAM power disable/force/state, fuse repair fields, PDP/HD memory power bits, LIVMIN SRAM disable, POFF, and FISO.
- Debug state: debug enable, async/test-clock selection, CR count max/current/expire.
- PHY reset and mode state: main PHY reset, TCA PHY/APB reset, test powerdown, DTB output, HDMI mode enable, ref range, TX VBOOST, RTUNE request/ack, CR mux selection, ref clock detect, SRAM init/load done, SRAM bypass.
- PHY power-gating state: PG mode, PCS/PMA/ANA power enables and stable bits, DP power-gate reset.
- PHY loopback and lane state: DP4 POR, per-lane RX-to-TX parallel loopback, per-lane TX-to-RX serial loopback, per-lane TX reset/disable/clock-ready/data-enable/request/ack.
- Electrical controls: per-lane termination, inversion, EQ bypass, HP protection, DCC trims, EQ main/pre/post cursor settings, TX boost, TX level, TX width, and misc TX calibration bits.
- MPLLB controls: SSC peak/stepsize/up-spread, FRACN denominator/remainder, multiplier/dividers, div5/word-div2/TX clock divider/state/SSC enable, div multiplier/clock enable/force/init-cal-disable, calibration force, FRACN enable, and PMIX enable.
- Fuse fields: per-lane EQ fuse values plus MPLLB V2I/frequency/charge-pump and DCO finetune/range fields.
- DMCU DPALT reserved shadow fields: per-lane reset/disable/clock-ready/data-enable/request/ack, per-lane pstate/MPLL enable, DPALT 4-lane/disable/disable-ack, refclk enable/request.
- Driver/firmware access arbitration: allow-driver-access, driver-access-blocked, and spare bits.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative:

1. A partial `RDPCSTX3` register tail is completed.
2. CR3 access macros are emitted.
3. DPCSRX receive-side macros are emitted.
4. Instance-4 TX and RDPCS TX/PHY macros are emitted.
5. CR4 access macros are emitted.
6. Instance-5 TX and RDPCS TX/PHY macros are emitted.
7. CR5 access macros are emitted.
8. The header guard is closed.

Runtime sequencing is imposed by external driver code using these masks. The field names imply expected hardware flows, such as asserting resets before enabling clocks/FIFOs, requesting PLL updates then polling pending bits, clearing FIFO errors with clear bits, and coordinating DPALT/driver access through allow/block bits, but this header does not enforce any of those sequences.

## State Model

The macros model packed 32-bit register state. Most state is hardware-owned or mixed read/write state represented by bit positions and masks:

- Reset state: PHY, CBUS, SRAM, TX, RX, TCA PHY/APB, and soft reset bits.
- Clock state: symbol clocks, div2 clocks, SRAM clock, external reference clock, reference clock detection, and clock-on status bits.
- FIFO state: per-lane enables, global FIFO enable/start, read-start delay, overflow/error status, clear, and mask bits.
- PLL/MPLLB state: update request/pending, multiplier/divider, SSC, FRACN, calibration, force, and state bits.
- DPALT state: disable, 4-lane mode, disable acknowledgements, block status, DMCU reserved lane-control mirrors, and driver access arbitration.
- PHY lane state: per-lane reset/disable/ready/data/req/ack, loopback, termination, inversion, equalization, boost, width, and level fields.
- Power and memory state: PCS/PMA/ANA power enable/stable bits, memory power controls, SRAM init/load completion, and fuse repair fields.
- Debug state: debug mux enables and selectors, test-debug write enable, CR count fields.

Because this is a macro header, it stores no software state itself. State consistency depends on callers applying the correct mask/shift pair against the intended register instance.

## Dependencies and Integration

This file depends only on the C preprocessor and the enclosing include guard from earlier lines. It does not include other headers in this chunk.

External dependencies are implicit:

- Register-address definitions for the same DPCS 2.0.0 block, usually from a companion offset header.
- AMDGPU/DC register access helpers that read, modify, and write hardware registers.
- Driver logic that knows which instance prefix (`DPCSTX4`, `RDPCSTX4`, `DPCSTX5`, `RDPCSTX5`, `DPCSRX`, `DPCSSYS_CRn`) corresponds to the active PHY/link.
- Hardware programming sequences for DPCS TX/RX, DPALT, PLL, memory power, and PHY lane controls.

The `DPCSTX4`/`RDPCSTX4` and `DPCSTX5`/`RDPCSTX5` macro families appear mechanically duplicated. That is useful for instance-specific register access but raises the need for driver code to select matching address and mask prefixes together.

## Risks

- The chunk starts with only the mask tail of `RDPCSTX3_RDPCSTX_PHY_CNTL11`; the matching shift macros and earlier masks for that register are outside this line range. A chunk merge must preserve the preceding chunk to avoid documenting `RDPCSTX3` incompletely.
- Many names include both a field suffix `..._MASK` and the generated suffix `_MASK`, producing identifiers such as `DPCS_REG_FIFO_ERROR_MASK_MASK` and `DPCS_RX_FIFO_ERROR_MASK_MASK`. This is expected generated naming, but it is easy for humans or scripts to confuse field-name `MASK` with macro-suffix `MASK`.
- Several fields are status/ack/pending/stable bits mixed beside writable request/enable/reset bits in the same register families. Incorrect read-modify-write handling can accidentally clear or toggle state if callers do not respect hardware semantics.
- `RDPCS_ALLOW_DRIVER_ACCESS` and `RDPCS_DRIVER_ACCESS_BLOCKED` imply arbitration with DMCU/firmware or DPALT ownership. Misuse can race firmware-controlled access paths.
- The repeated instance-4 and instance-5 blocks are nearly identical; copy/paste or macro-prefix mismatches in driver code could apply a mask for one instance to another instance's register address.
- Large masks such as `0xFFFFFFFFL`, `0x80000000L`, and other `L`-suffixed constants rely on caller expression types. Existing kernel macro usage generally handles this, but signedness warnings or unintended sign extension are possible if these constants are used in narrow or signed contexts.
- This generated header does not encode access width, read-only/write-only semantics, reset values, or side effects. The field names alone are insufficient for safe programming of clear, pending, stable, and ack bits.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the file, the include guard open, earlier DPCSTX/RDPCSTX instances, and the missing `RDPCSTX3_RDPCSTX_PHY_CNTL11` shift definitions plus earlier masks. This chunk cannot independently describe all `RDPCSTX3` APIs.
- Companion address/offset definitions are not visible here. To connect these masks to concrete MMIO locations, the merged report should reference the matching DPCS 2.0.0 offset header.
- Driver call sites that use these macros are outside this source file. Access direction, sequencing, and side effects must be inferred from AMDGPU/DC code and hardware documentation, not from this mask header alone.
- The file ends in this chunk with `#endif`, so there is no later source content in this file after line 3912. Cross-file consumers remain unresolved.

