# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_0_0_default.h

## Purpose

This header records reset/default values for AMD MMHUB 2.0.0 hardware registers. It is a generated-style register-definition companion: every public symbol is a preprocessor macro whose name ends in `_DEFAULT` and whose value is a 32-bit hexadecimal register reset value.

The file does not implement runtime behavior. Its value is as a stable data source for low-level GPU driver code that needs to initialize, compare, restore, or document MMHUB register state for this ASIC generation.

## Important APIs/Data Structures

- Include guard: `_mmhub_2_0_0_DEFAULT_HEADER`.
- Main API surface: 855 `#define` constants of the form `mm<REGISTER>_DEFAULT`.
- Address block grouping comments divide the macro table into hardware register regions:
  - `mmhub_dagbdec`: DAGB read/write client, virtual channel, credit, pending, FIFO, reserve, and performance-counter defaults.
  - `mmhub_mmea_mmeadec`: MMEA DRAM/IO client-to-group maps, group-to-VC maps, arbitration priority, address normalization, DRAM address decode, SDP, error, clock-gating, and performance-counter defaults.
  - `mmhub_pctldec`: MMHUB power/control, deep sleep, RENG RAM access, state-save ranges, and performance-counter defaults.
  - `mmhub_l1tlb_mmvml1pfdec`, `mmhub_l1tlb_mmvml1pldec`, `mmhub_l1tlb_mmvml1prdec`: L1 TLB status and performance-counter defaults.
  - `mmhub_mmutcl2_mmatcl2dec`: ATC L2 control, cache data, status, clock-gating, memory-power, and SDP-port defaults.
  - `mmhub_mmutcl2_mmvml2pfdec`: VM L2 control, invalidation control, protection-fault handling, identity aperture, clock-gating, parity, IH logging, and walker throttle defaults.
  - `mmhub_mmutcl2_mmvml2vcdec`: VM context, invalidate-engine, page-table base, start, and end defaults.
  - `mmhub_mmutcl2_mmvml2pldec`, `mmhub_mmutcl2_mmvml2prdec`: VM L2 performance-counter config/result defaults.
  - `mmhub_mmutcl2_mmvmsharedhvdec`, `mmhub_mmutcl2_mmvmsharedpfdec`, `mmhub_mmutcl2_mmvmsharedvcdec`: virtualization/shared MMIO, VF, MARC, PCIe ATS, aperture, frame-buffer, and HBM address defaults.
  - `mmhub_mmutcl2_mmatcl2pfcntrdec`, `mmhub_mmutcl2_mmatcl2pfcntldec`: ATC L2 performance-counter defaults.

Repeated macro families are an important part of the data model. Examples include `mmDAGB0_RDCLI0_DEFAULT` through `mmDAGB0_RDCLI18_DEFAULT`, `mmDAGB0_WRCLI0_DEFAULT` through `mmDAGB0_WRCLI18_DEFAULT`, `mmMMVM_CONTEXT0_*_DEFAULT` through `mmMMVM_CONTEXT15_*_DEFAULT`, `mmMMVM_INVALIDATE_ENG0_*_DEFAULT` through `mmMMVM_INVALIDATE_ENG17_*_DEFAULT`, and VF-specific virtualization macros ending in `VF0_DEFAULT` through `VF31_DEFAULT` or `VF_0_DEFAULT` through `VF_31_DEFAULT`.

## Control Flow

There is no control flow in this file. Inclusion is controlled only by the header guard:

1. If `_mmhub_2_0_0_DEFAULT_HEADER` is already defined, the compiler skips the body.
2. Otherwise the guard is defined and the register default macros become available to the including translation unit.
3. The file ends with `#endif`.

Any ordering semantics are declarative rather than executable. The macros are laid out by address-block comment and then by register family, which lets consuming code or generated tooling correlate defaults with other register address, shift, and mask headers for the same MMHUB version.

## Dependencies

This header has no `#include` directives and declares no C types, functions, variables, enums, or structs. It depends only on the C preprocessor.

The practical dependency is naming consistency with the companion register definition set for MMHUB 2.0.0. Consumers need register address macros and bit-field mask/shift macros from adjacent generated headers to turn these `_DEFAULT` values into register writes or validation checks.

## Integration Points

The integration point is compile-time symbol inclusion. Driver code can include this header and refer to constants such as `mmMMVM_L2_CNTL_DEFAULT`, `mmMMVM_CONTEXT0_CNTL_DEFAULT`, `mmMMMC_VM_MX_L1_TLB_CNTL_DEFAULT`, or `mmPCTL_MISC_DEFAULT` when configuring or validating MMHUB state.

The major expected integration patterns are:

- ASIC bring-up or reset paths comparing programmed register state against documented reset defaults.
- Power-management or suspend/resume paths restoring MMHUB control, clock-gating, and state-save related registers.
- VM/MMU setup code using L1/L2 TLB, invalidate engine, context, aperture, and fault-control defaults as baselines before programming runtime-specific addresses.
- Diagnostics and performance tooling using performance-counter default values before selecting specific counter events.
- Generated register tooling that expects `_DEFAULT` macro names to align exactly with register address names from companion headers.

## Risks

- These constants encode hardware contract values. A single wrong hex literal can cause subtle GPU initialization, VM fault handling, power-management, or performance-counter behavior changes.
- Many macros are large repeated families with only numeric suffixes changing. Manual edits risk off-by-one, copy/paste, or inconsistent suffix formatting errors.
- Default values are not self-describing at bit-field level in this file. Correct interpretation requires companion mask/shift definitions and hardware documentation.
- Several defaults use all-zero or all-one values for broad register families. Those values may mean disabled, reserved, reset, or mask-all depending on the register, so consumers should not infer semantics from the literal alone.
- The header guard name and macro names are global preprocessor symbols. Renaming or duplicating them can create compile-time collisions or make generated include ordering fragile.
- This file has no local validation that every register address has a default, or that every default has a matching address definition.

## Test/Build Signals

- A successful C build of consumers including this header is the primary signal; the file itself contains only preprocessor constants.
- Preprocessor smoke checks can verify that the header is self-contained because it has no include dependencies.
- Static checks should confirm the include guard closes correctly, every register default macro follows the expected `mm..._DEFAULT` naming convention, and all values are valid hexadecimal integer constants.
- Integration tests for GPU initialization, VM context setup, MMHUB invalidation, suspend/resume, and performance counters are the meaningful behavioral signals because this header's values only affect behavior when consumed by driver code.
- Generated-header consistency checks should compare this file against companion MMHUB 2.0.0 address and bit-field headers to catch missing, extra, or renamed register default symbols.
