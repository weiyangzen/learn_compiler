# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_1_0_d.h

## Purpose

This header is a generated-style register address map for AMD OSS 1.0 GPU blocks. It contains only preprocessor constants and an include guard, mapping symbolic `mm*` and `ix*` register names to numeric offsets used by AMDGPU register access code.

The file covers OSS 1.0-facing registers for secure/client indexed registers, HDP/XDP host-data-path registers, IH interrupt-handler registers, SDMA/DMA registers, SEM mailbox registers, SRBM control/status/debug registers, display/test strap registers, and a small XDMA overflow register. It does not implement behavior directly; it provides the hardware address vocabulary consumed by driver code and companion bitfield headers.

## Important APIs/Data Structures

- `ix*` constants identify indexed or indirect register offsets, including `ixCLIENT{0..3}_*`, `ixKHFS*`, `ixKSESSION*`, `ixKSIG*`, `ixEXP*`, `ixLX*`, `ixKEFUSE*`, `ixHFS_SEED*`, `ixRINGOSC_MASK`, and port status registers.
- `mm*` constants identify memory-mapped register indices, including `mmHDP_*`, `mmHDP_XDP_*`, `mmIH_*`, `mmDMA_*`, `mmSEM_*`, `mmSRBM_*`, `mmCC_*`, `mmDC_TEST_DEBUG_*`, `mmUVD_CONFIG`, `mmVCE_CONFIG`, and `mmXDMA_MSTR_MEM_OVERFLOW_CNTL`.
- The header uses no structs, enums, functions, or inline helpers. Its public API is the set of macro names and numeric register offsets.
- The paired mask/shift definitions live in `oss_1_0_sh_mask.h`; this file supplies the register addresses that those masks apply to.

## Control Flow

There is no runtime control flow. The only compile-time control is the `OSS_1_0_D_H` include guard. During compilation, C source files include this header so register access macros or functions can reference stable symbolic names instead of hard-coded offsets.

Typical use is:

1. Select a register constant such as `mmIH_RB_CNTL` or `mmHDP_MISC_CNTL`.
2. Use a companion mask/shift macro from `oss_1_0_sh_mask.h` when constructing or decoding bitfields.
3. Pass the register offset to AMDGPU register read/write helpers elsewhere in the driver.

## Dependencies

- This header has no `#include` dependencies.
- It depends on the surrounding AMDGPU convention that `mm` names are MMIO register indices and `ix` names are indexed/indirect register offsets.
- Correct use depends on companion bitfield metadata in `oss_1_0_sh_mask.h`.
- It is hardware-generation-specific: constants are valid for OSS 1.0 register layouts and should not be assumed valid for OSS 2.0 or later despite overlapping names.

## Integration Points

- AMDGPU ASIC-specific initialization, interrupt, SDMA/DMA, HDP, SRBM, and power/reset paths can include this header to address OSS 1.0 registers.
- IH integration points include ring-buffer base/read/write pointer/control/status registers such as `mmIH_RB_BASE`, `mmIH_RB_RPTR`, `mmIH_RB_WPTR`, `mmIH_CNTL`, and `mmIH_STATUS`.
- HDP/XDP integration points include host path control, nonsurface configuration, MEMIO command/data/status registers, peer-to-peer BAR/mailbox programming, flush counters, busy/sticky status, and debug registers.
- DMA integration points include graphics DMA ring/IB controls, status, timers, power, clock, and power-gating FSM registers.
- SRBM integration points include status polling, soft reset, read-error interrupt handling, clock-enable timing, CAM index/data, debug snapshots, and perf counters.
- Secure/client indexed register groups expose four clients and related key/session/seed/fuse-style fields through `ix*` symbols.

## Risks

- Register offsets are hardware contracts. A wrong value can write the wrong register and cause hangs, broken interrupts, bad DMA behavior, or corrupted device state.
- OSS 1.0 and OSS 2.0 share many names but not full coverage or layout. Accidentally including the wrong generation header can compile cleanly while programming the wrong hardware.
- The file is generated-looking and has no semantic type checking. The compiler cannot distinguish a DMA register from an HDP register if both are `#define` integers.
- Reserved register names and undocumented client/key fields should not be inferred as safe to program solely from their presence.
- Some macro names reflect legacy naming such as `DMA_*` rather than `SDMA0_*`; mixing these with later-generation `SDMA*` definitions can create migration mistakes.

## Test/Build Signals

- Build signal: any consumer that includes this header should compile without additional dependencies because the file is standalone.
- Preprocessor signal: include guard `OSS_1_0_D_H` prevents duplicate macro definition through repeated inclusion.
- Integration signal: successful AMDGPU builds for OSS 1.0 ASIC support indicate macro names still match consumer expectations.
- Runtime signal: device bring-up, interrupt ring operation, HDP flush/MEMIO paths, SDMA/DMA ring setup, and reset/status polling are the meaningful hardware validation points.
- There are no unit tests local to this header; correctness is mainly validated by compile-time name resolution and hardware-level driver tests.
