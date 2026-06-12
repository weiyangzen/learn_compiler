# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_3_offset.h

## Purpose

This header is a generated AMDGPU register-offset map for the DPCS 2.0.3 display PHY/control block. It gives C preprocessor names for the memory-mapped register addresses used by driver code that configures DPCSTX and RDPCSTX instances. The file is data-only: it contains copyright/license text, an include guard, address-block comments, `mm...` register offset macros, and matching `..._BASE_IDX` macros.

The covered hardware view has two repeated transmit/controller instances:

- `DPCSTX0` and `RDPCSTX0` at the base address block `0x0`, with offsets beginning at `0x2928`.
- `DPCSTX1` and `RDPCSTX1` at the base address block `0x360`, with offsets beginning at `0x2a00`.

## Important APIs/Data Structures

The public surface is the macro namespace:

- `mmDPCSTX0_DPCSTX_TX_CLOCK_CNTL`, `mmDPCSTX0_DPCSTX_TX_CNTL`, `mmDPCSTX0_DPCSTX_CBUS_CNTL`, `mmDPCSTX0_DPCSTX_INTERRUPT_CNTL`, `mmDPCSTX0_DPCSTX_PLL_UPDATE_ADDR`, and `mmDPCSTX0_DPCSTX_PLL_UPDATE_DATA`.
- `mmRDPCSTX0_RDPCSTX_CNTL`, clock/interrupt/PLL-update registers, CR address/data registers, scratch, and `mmRDPCSTX0_RDPCSTX_PHY_CNTL0` through `mmRDPCSTX0_RDPCSTX_PHY_CNTL14`.
- Equivalent `DPCSTX1` and `RDPCSTX1` macro families for the second instance.
- Every register macro has a sibling `..._BASE_IDX` macro, and all base indices in this file are `2`.

There are no C structs, enums, inline functions, or typed APIs. Consumers combine these offset constants with AMDGPU register-access helpers elsewhere in the driver.

## Control Flow

There is no executable control flow in this header. Its operational role is indirect:

1. Driver code includes the generated ASIC register headers selected for a GPU family.
2. A caller chooses the instance-specific `mm...` offset macro for a DPCSTX or RDPCSTX register.
3. Register-access helpers use the offset and `BASE_IDX` bank selector to read, write, or modify hardware state.
4. Field-level manipulation is expected to come from the companion shift/mask header for the same register generation.

The register layout is regular: the DPCSTX registers for instance 1 are displaced from instance 0, and the RDPCSTX PHY control sequence is contiguous within each instance.

## Dependencies

The file has no `#include` dependencies. It depends on the broader AMDGPU register-header convention:

- `mm` prefixes name MMIO/register offsets.
- `BASE_IDX` constants identify the register aperture or base-table index used by register-access macros.
- Field masks are not defined here; companion `*_sh_mask.h` headers provide shifts and masks for bit-level operations.

The include guard `_dpcs_2_0_3_OFFSET_HEADER` prevents duplicate macro definition during compilation.

## Integration Points

This header integrates with display-core and low-level AMDGPU code that needs DPCS 2.0.3 register addresses. Likely integration points include:

- Clock and symbol-clock setup through `DPCSTX*_DPCSTX_TX_CLOCK_CNTL`.
- TX FIFO, reset, data ordering, and PLL-update sequencing through `DPCSTX*_DPCSTX_TX_CNTL` and PLL update address/data registers.
- CBUS command/reset handling through `DPCSTX*_DPCSTX_CBUS_CNTL`.
- Interrupt/error handling through DPCSTX and RDPCSTX interrupt control registers.
- RDPCSTX PHY setup through `RDPCSTX*_RDPCSTX_PHY_CNTL0` to `PHY_CNTL14`.
- Register-indirect CR access through `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`.

Because these macros are untyped preprocessor definitions, correctness depends on consumers pairing offsets with the matching ASIC version and matching field-mask header.

## Risks

- Offset drift is high impact: a wrong hex value can redirect reads/writes to an unrelated hardware register.
- Version mix-ups are plausible because DPCS 2.0.3 and later DPCS headers share many macro names while not always sharing the full register set.
- The file has only two DPCSTX/RDPCSTX instances; code assuming more instances must not use this map unless the target hardware actually exposes only these blocks.
- `BASE_IDX` is uniform and easy to copy mechanically, but a single incorrect base index would be hard to detect from C type checking.
- There is no semantic validation in the header; reserved holes and generation differences must be respected by register programming code.

## Test/Build Signals

Build signals are mostly compile-time:

- Successful compilation of AMDGPU display code using DPCS 2.0.3 offsets verifies that macro names and include guards are syntactically valid.
- Missing or renamed macros surface as preprocessor/compiler errors in consumers.
- Runtime validation requires hardware or emulation capable of exercising DisplayPort/USB-C PHY programming paths, because the header itself cannot prove offset correctness.
- Useful smoke coverage would include display bring-up, link training, PHY reset/power sequencing, PLL update paths, interrupt masking/clearing, and suspend/resume on hardware that selects this register map.
