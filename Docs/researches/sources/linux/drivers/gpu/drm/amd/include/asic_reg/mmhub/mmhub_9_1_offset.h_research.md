# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_offset.h

## Purpose

`mmhub_9_1_offset.h` is an AMDGPU hardware register offset map for the MMHUB 9.1 block. It contains preprocessor constants that name memory-mapped MMHUB registers and assign each name a register offset plus a companion base-index macro. Driver code can use these symbolic names instead of embedding numeric offsets for MMHUB read/write clients, memory-management engines, page-control logic, virtual-memory TLB/L2 controls, aperture registers, virtualization-related registers, and ATC L2 performance counters.

The file is data-only. It does not implement algorithms, policy, or hardware sequencing; its purpose is to preserve the ASIC register layout as compile-time constants.

## Important APIs and Data Structures

The file exposes one include-guarded macro namespace:

- `_mmhub_9_1_OFFSET_HEADER` prevents repeated inclusion.
- `mm<REGISTER_NAME>` macros hold register offsets. Examples include `mmDAGB0_RDCLI0`, `mmMMEA0_DRAM_WR_CLI0`, `mmPCTL0_CMD`, `mmVM_L2_CNTL`, `mmMC_VM_FB_LOCATION_BASE`, and `mmATC_L2_PERFCOUNTER0_CFG`.
- `mm<REGISTER_NAME>_BASE_IDX` macros provide the register base index used by AMDGPU register access helpers. In this file, every base index is `0`.

There are 953 register-offset macros and 953 matching `_BASE_IDX` macros. The register offsets range from `0x0000` through `0x084a`, grouped by address-block comments. The comments also record the corresponding hardware block base addresses, such as `0x68000` for `mmhub_dagbdec` and `0x6a120` for `mmhub_utcl2_atcl2pfcntldec`.

The important register groups are:

- `mmhub_dagbdec` at base address `0x68000`: 256 registers for DAGB read/write clients, control, clock gating, burst/timer tuning, pending-status registers, and virtual-channel controls.
- `mmhub_ea_mmeadec` at `0x68400`: 290 registers for MMEA read/write client mappings, debug, clock gating, and status paths, split across `MMEA0` and `MMEA1`.
- `mmhub_pctldec` at `0x68e00`: 32 page-control registers, including `PCTL`, `PCTL0`, `PCTL1`, and `PCTL2` control, command, data, and status offsets.
- `mmhub_l1tlb_*` blocks at `0x69600` through `0x69680`: L1 TLB controls, power/clock controls, performance selection, and request/return-credit status.
- `mmhub_utcl2_*` blocks at `0x69900` through `0x6a120`: UTCL2, VM L2, invalidation, fault, retry, context, aperture, framebuffer-location, virtualization, IOMMU/ATS, and performance-counter registers.

## Control Flow

There is no runtime control flow in this header. The only preprocessing control flow is the include guard:

1. If `_mmhub_9_1_OFFSET_HEADER` is already defined, the compiler skips the file body.
2. Otherwise, the guard is defined and the register macros become available to the including translation unit.
3. The file ends with the matching `#endif`.

At runtime, control flow belongs to whichever AMDGPU driver code includes this header and passes these constants into register access macros or functions. This header only supplies the numeric operands.

## Dependencies

The file has no `#include` directives and defines no C types, functions, or variables. Its direct dependency surface is limited to the C preprocessor.

Its practical dependencies are external and implicit:

- Register access helpers elsewhere in the AMDGPU driver are expected to understand the `mm...` and `mm..._BASE_IDX` naming convention.
- Companion register headers normally provide bit masks and shifts for the same hardware generation; this offset header only identifies register locations.
- The numeric values must match the MMHUB 9.1 hardware specification. The header itself has no validation logic.

## Integration Points

The integration point is symbolic register addressing. Call sites can include this header and use pairs such as `mmVM_L2_CNTL` and `mmVM_L2_CNTL_BASE_IDX` when reading or writing MMHUB registers. The `_BASE_IDX` constants let common AMDGPU register helpers select the correct base-address table entry while the offset macro selects the register within that block.

The address-block comments are also integration documentation for generated or manually audited register tables. They tie contiguous macro ranges to hardware decoder regions:

- DAGB decoder registers for client routing and pending read/write state.
- MMEA decoder registers for memory-management engine client IDs and debug/status controls.
- PCTL decoder registers for page-control command/data paths.
- L1 TLB and UTCL2 decoder registers for address translation, VM invalidation, faults, retries, context controls, and clock/power behavior.
- Shared VM aperture and framebuffer registers used by memory initialization and virtualization paths.
- ATC L2 performance counter registers used by profiling or diagnostic paths.

Because this is an offset header, it is likely included indirectly by ASIC-specific register bundles rather than manipulated as a standalone component.

## Risks

The main risk is silent hardware misprogramming. A wrong offset or mismatched base index can make otherwise valid driver code access the wrong MMHUB register. That can surface as VM faults, GPU hangs, bad aperture programming, broken virtualization behavior, invalid performance counter reads, or power/clock-gating regressions.

Other risks are mostly maintenance-related:

- The file is generated-style data; hand edits can easily break alignment with the hardware source of truth.
- The long runs of numbered client registers make copy/paste or sequence errors hard to review manually.
- Register names are public preprocessor symbols inside the including translation unit, so collisions or stale includes can produce confusing build failures.
- Every `_BASE_IDX` value is `0`; if future integration expects multiple base indices, this file would need coordinated updates with the register access tables.
- This header does not define bit fields. Using the correct offset with an incompatible mask/shift header for another MMHUB generation would still compile but could program incorrect bits.

## Test and Build Signals

Useful build signals are compiler-level rather than unit-test-level because this file is a macro table:

- Any missing include guard terminator or malformed macro would be caught by compiling AMDGPU translation units that include the MMHUB 9.1 register bundle.
- Duplicate or renamed macros would show up as compile errors only where consumers reference the affected names.
- Offset value mistakes generally require hardware-oriented validation, register-table comparison, or GPU driver tests on MMHUB 9.1 ASICs; they are unlikely to be caught by ordinary host-only unit tests.
- A lightweight consistency check can count the paired macros. In the inspected file, there are 953 non-`_BASE_IDX` register macros and 953 `_BASE_IDX` macros, with all base-index values set to `0`.
- Block-boundary checks can compare the 17 address-block comments and their register counts against the authoritative hardware register database.

