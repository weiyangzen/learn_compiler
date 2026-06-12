# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_offset.h

## Purpose
This header is a generated-style register offset map for AMD GPU MMHUB 2.0.0 registers. It assigns symbolic names to MMHUB register offsets and pairs each register with a `_BASE_IDX` selector, letting driver code address hardware registers by stable names instead of embedding raw offsets.

The file covers MMHUB address decoding, memory-mapping engine arbitration, power/control, L1 TLB, ATC L2, VM aperture, virtualization, PCIe ATS, and performance-counter register ranges. It does not implement behavior; its value is the exact register naming and offset contract used by MMHUB-specific driver code.

## Important APIs/Data Structures
- Include guard: `_mmhub_2_0_0_OFFSET_HEADER` prevents duplicate macro definitions.
- Register offset macros: every hardware register has a `mm...` macro such as `mmDAGB0_RDCLI0`, `mmMMEA0_DRAM_RD_CLI2GRP_MAP0`, `mmPCTL_MISC`, `mmMMVM_L2_CNTL`, or `mmMMMC_VM_FB_LOCATION_BASE`.
- Base-index macros: each offset has a matching `mm..._BASE_IDX` macro. In this file all visible base-index values are `0`, which indicates the same register-base table slot for these MMHUB 2.0.0 offsets.
- Address-block comments: comments group registers by decoded hardware block and document the base MMIO address, including `mmhub_dagbdec` at `0x68000`, `mmhub_mmea_mmeadec` at `0x68400`, `mmhub_pctldec` at `0x68e00`, L1 TLB blocks at `0x69600` through `0x69670`, and MMUTCL2/VM blocks from `0x69900` through `0x6a220`.
- Major macro families include `mmDAGB0_*`, `mmMMEA0_*`, `mmPCTL*`, `mmMMMC_VM_*`, `mmMM_ATC_L2_*`, and `mmMMVM_*`.

## Control Flow
There is no executable control flow. The file is consumed by preprocessor expansion: C code includes the header, passes these symbolic register names into register read/write helpers, and the compiler substitutes the numeric offsets and base-index constants.

The structural flow of the file is hardware-block ordered. It starts with DAGB read/write client and credit registers, moves through MMEA address-decode and arbitration registers, then PCTL power/control and save-range registers, L1 TLB status/performance ranges, ATC L2 control/status/cache/performance ranges, VM L2 fault/cache/ATS ranges, shared VM aperture ranges, and final ATC L2 performance-counter control ranges.

## Dependencies
- The header has no `#include` dependencies and defines only preprocessor constants.
- Consumers depend on the register naming convention: an offset macro and a same-name `_BASE_IDX` macro are expected to be available together.
- Bit layout is intentionally not described here; consumers need companion shift/mask headers for field definitions and any default-value headers for reset defaults.
- The numeric offsets are relative register indices associated with the documented address-block base comments, not standalone high-level driver state.

## Integration Points
- AMDGPU MMHUB setup, fault handling, virtualization, aperture programming, cache/TLB control, and performance-monitoring code can include this file to access MMHUB 2.0.0 registers.
- Register access helpers typically combine `mmREGISTER` with `mmREGISTER_BASE_IDX` to choose the correct MMIO base and offset.
- The file is part of the `asic_reg/mmhub` generated register corpus and is intended to align with same-version companion headers such as shift/mask and default-value definitions.
- The address-block grouping provides a bridge from hardware documentation to driver implementation, making it easier to correlate driver register writes with DAGB, MMEA, PCTL, L1 TLB, ATC L2, and VM shared decode blocks.

## Risks
- Register offsets are hardware ABI data. A wrong value can direct driver reads or writes to the wrong register with no type-system protection.
- The macros are untyped constants, so invalid combinations of offset macros, base-index macros, and field masks can compile successfully.
- Reserved ranges such as the long `mmDAGB0_RESERVE*` sequence should not be treated as safe programmable registers without hardware documentation.
- The all-zero `_BASE_IDX` pattern is easy to copy forward incorrectly if a later ASIC revision uses a different base index.
- Because this is generated-style data, manual edits risk drifting from hardware source-of-truth files and from companion mask/default headers.

## Test/Build Signals
- A normal kernel or driver build verifies that included macro names exist and that duplicate definitions are guarded, but it does not validate hardware correctness of the offsets.
- Compile failures in MMHUB users are the main signal for renamed, removed, or missing register macros.
- Runtime validation is indirect: successful MMHUB initialization, VM aperture programming, fault reporting, power-state transitions, virtualization behavior, and performance-counter reads all depend on these offsets matching the target ASIC.
- The file has no local unit tests or executable assertions; review should focus on consistency with the generated register source and same-version companion headers.
