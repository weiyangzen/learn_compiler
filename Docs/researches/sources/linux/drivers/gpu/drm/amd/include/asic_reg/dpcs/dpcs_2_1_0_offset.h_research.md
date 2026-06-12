# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_offset.h

## Purpose

This header is a generated register-offset map for the AMD DPCS 2.1.0 display PHY/control block. It exposes `mm...` offset macros and matching `..._BASE_IDX` macros for DPCSTX, RDPCSTX, and DPCSSYS CR address/data registers. Compared with the smaller DPCS 2.0.3 map, this version covers more repeated transmitter instances and adds offsets for debug, SRAM, spare/control, DPALT, PHY fuse, RX load, and extended PHY control registers.

The file is declarative and contains no executable code. Its role is to let AMDGPU display code address the correct hardware registers for the DPCS 2.1.0 generation.

## Important APIs/Data Structures

The API consists only of preprocessor constants:

- `mmDPCSTX<n>_DPCSTX_TX_CLOCK_CNTL`, `TX_CNTL`, `CBUS_CNTL`, `INTERRUPT_CNTL`, `PLL_UPDATE_ADDR`, `PLL_UPDATE_DATA`, and `DEBUG_CONFIG` for DPCSTX instances.
- `mmRDPCSTX<n>_RDPCSTX_CNTL`, `CLOCK_CNTL`, `INTERRUPT_CONTROL`, `PLL_UPDATE_DATA`, CR address/data, `RDPCS_TX_SRAM_CNTL`, scratch, spare, `CNTL2`, DPALT/DMCU control registers, debug registers, `PHY_CNTL0` through `PHY_CNTL17`, `PHY_FUSE0` through `PHY_FUSE3`, and `PHY_RX_LD_VAL` for RDPCSTX instances.
- `mmDPCSSYS_CR<n>_DPCSSYS_CR_ADDR` and `mmDPCSSYS_CR<n>_DPCSSYS_CR_DATA` aliases for each instance's indirect CR address/data registers.
- Every register has a `..._BASE_IDX` macro, and all base indices shown are `2`.

The instance blocks are repeated at base-address comments `0x0`, `0x360`, `0x6c0`, `0xa20`, and `0xd80`, giving five DPCSTX/RDPCSTX/CR groups numbered 0 through 4.

## Control Flow

There is no direct control flow. The indirect usage path is:

1. GPU-family-specific display code includes the generated DPCS 2.1.0 offset definitions.
2. A caller selects a transmitter instance and register macro.
3. Register helpers combine the offset with the base index to perform MMIO access.
4. Companion shift/mask headers supply the bit fields used to construct register values.

The structure of the file reflects the programming model: each DPCSTX block owns high-level TX clock/control/CBUS/PLL/debug registers, each RDPCSTX block owns lower-level clock, interrupt, SRAM, DPALT, debug, PHY, fuse, and load-value registers, and the DPCSSYS CR aliases point at the same CR address/data offsets for indirect access.

## Dependencies

The header has no `#include` directives and no type dependencies. It depends on these conventions:

- AMDGPU register access code understands the `mm...` offset naming style and `BASE_IDX` base selector.
- Field-level operations come from matching DPCS 2.1.0 shift/mask definitions.
- The selected ASIC must implement the five listed instances and the extended register set.

The include guard `_dpcs_2_1_0_OFFSET_HEADER` prevents repeat inclusion.

## Integration Points

Integration points include:

- DisplayPort/HDMI PHY bring-up through DPCSTX TX clock/control and RDPCSTX PHY control registers.
- PLL programming through DPCSTX PLL update registers and RDPCSTX MPLL/PHY-related control registers.
- SRAM power/init handling through `RDPCS_TX_SRAM_CNTL`, scratch, spare, and `CNTL2` registers.
- DP alternate-mode and DMCU-mediated control through `RDPCSTX_DMCU_DPALT_*` and `RDPCSTX_DPALT_CONTROL_REG`.
- Debug and diagnostics through DPCSTX and RDPCSTX debug configuration registers.
- Fuse and trim handling through `RDPCSTX_PHY_FUSE0` through `PHY_FUSE3` and `PHY_RX_LD_VAL`.
- CR indirect access through the per-instance DPCSSYS CR address/data aliases.

The repeated instance layout allows driver code to map logical link/PHY instances to a predictable macro family, but it also requires the caller to choose the correct generation-specific header.

## Risks

- This header shares many macro names with earlier DPCS versions; including the wrong version or mixing offset and shift/mask versions can compile but program the wrong registers.
- The 2.1.0 map has five instances, while smaller maps may expose fewer. Instance-count assumptions must come from the ASIC configuration, not from unrelated headers.
- Several DPCSSYS CR aliases reuse the same offsets as per-instance RDPCS CR address/data registers. This is intentional but can confuse audits that look for duplicate addresses.
- Extended registers such as DPALT, DMCU, fuse, and `PHY_CNTL15` to `PHY_CNTL17` likely have sequencing constraints outside this header.
- All constants are untyped macros, so a wrong instance prefix or register-family prefix will not be caught by the compiler if the macro exists.

## Test/Build Signals

Compile-time signals:

- Consumers targeting DPCS 2.1.0 should compile cleanly when all expected `mm...` and `..._BASE_IDX` macros are present.
- Missing macros expose integration errors as preprocessor/compiler failures.

Runtime signals:

- Display link bring-up across all exposed instances can validate base offsets and repeated block spacing.
- Hotplug, suspend/resume, DPALT mode transitions, and multi-display tests can exercise control, interrupt, PHY, and DMCU/DPALT register groups.
- PHY tuning or link-rate coverage should touch fuse/load-value and extended PHY control offsets.
- Debug register access paths can validate the added DPCSTX/RDPCSTX debug offsets without changing functional display state.
