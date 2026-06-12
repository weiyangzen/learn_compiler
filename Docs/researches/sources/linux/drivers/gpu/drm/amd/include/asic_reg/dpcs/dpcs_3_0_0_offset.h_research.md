# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_offset.h

## Purpose

This header is an AMDGPU Display Core register-offset map for the DPCS 3.0.0 hardware block. It does not implement executable logic; it publishes preprocessor constants that name memory-mapped register offsets and their register base index for DPCSTX, RDPCSTX, and DPCSSYS control-register windows.

The constants let DCN 3.0 era display code address DisplayPort/PHY-related DPCS transmitter registers through the common AMD register access macros without hard-coding numeric offsets at each call site.

## Important APIs and Data Structures

The file's public API is entirely macro definitions:

- `mmDPCSTX<N>_DPCSTX_*` names per-transmitter DPCSTX register offsets for TX clock control, TX control, CBUS control, interrupt control, PLL update address/data, and debug configuration.
- `mmRDPCSTX<N>_RDPCSTX_*` names the RDPCSTX register offsets for control, clock, interrupts, PLL update data, CR address/data, SRAM control, scratch/spare, PHY controls, PHY fuse values, RX load value, DPALT controls, and debug configuration.
- `mmDPCSSYS_CR<N>_DPCSSYS_CR_ADDR` and `mmDPCSSYS_CR<N>_DPCSSYS_CR_DATA` alias the per-instance control-register address/data window.
- Every register macro has a paired `*_BASE_IDX` macro, and all base indices in this file are `2`.

The header guard is `_dpcs_3_0_0_OFFSET_HEADER`. There are no C types, functions, inline helpers, enums, or stateful data structures.

## Control Flow

There is no runtime control flow. Inclusion is controlled by the header guard, then the compiler sees a flat sequence of `#define` constants.

The register layout follows a repeated instance pattern:

- Instance 0 starts around DPCSTX offset `0x2928` and RDPCSTX offset `0x2930`.
- Instance 1 starts around `0x2a00` / `0x2a08`.
- Instance 2 starts around `0x2ad8` / `0x2ae0`.
- Instance 3 starts around `0x2bb0` / `0x2bb8`.
- Instance 4 starts around `0x2c88` / `0x2c90`.
- Instance 5 starts around `0x2d60` / `0x2d68`.

Within each instance, the DPCSTX block is listed first, followed by the larger RDPCSTX block. For instances 0 through 4, a small DPCSSYS CR alias block follows and points at the same CR address/data offsets as the matching RDPCSTX CR registers. Instance 5 includes DPCSTX and RDPCSTX entries but no separate `mmDPCSSYS_CR5_*` aliases in this file.

## Dependencies

This file has no `#include` dependencies and only depends on the C preprocessor. Its SPDX license and copyright identify it as MIT-licensed AMD register metadata.

The meaningful dependencies are downstream consumers that include this file alongside matching mask/shift headers and register access helpers. In the AMD display tree, direct includes of this header appear in DCN 3.0 display code such as IRQ service, GPIO hardware translation/factory, resource construction for DCN 3.0/3.0.1/3.0.2, and the DCN 3.0 clock manager.

## Integration Points

The constants integrate with AMDGPU's register access layer, where an offset macro and its `*_BASE_IDX` companion are typically passed into generated accessor macros or register tables. Consumers rely on the exact macro spelling to construct register lists and on the numeric value to address the right hardware register.

This file is part of a family of generated ASIC register headers under `include/asic_reg/dpcs/`. Adjacent versions such as DPCS 2.x and 3.0.3 expose similarly named symbols, allowing DCN-generation-specific code to select the appropriate hardware map by including the matching offset header.

## Risks

The main risk is silent hardware misprogramming if an offset or base index is wrong. These macros are compile-time constants, so a syntactically valid but incorrect value can still build and then read or write the wrong MMIO register.

The repeated instance layout also makes copy/paste or generator errors plausible. A wrong instance stride, missing alias, or swapped CR address/data value would be difficult to catch through ordinary unit tests and might only show up on specific display configurations.

Another integration risk is mixing this offset header with mask/shift headers or code paths from a different DPCS version. The macro names can overlap across versions, so include ordering and DCN generation selection must stay consistent.

## Test and Build Signals

There are no direct tests for this header. Useful build signals are successful compilation of AMDGPU display code that includes `dpcs_3_0_0_offset.h`, with no macro redefinition or missing-symbol errors.

Runtime validation comes from hardware-facing display tests: successful DCN 3.0 display initialization, DisplayPort link bring-up, interrupt handling, PHY configuration, clock programming, and DP alternative-mode behavior. Failures in those areas can indicate incorrect register offsets even when the kernel build succeeds.
