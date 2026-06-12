# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h

## Purpose

This header is a generated-style register offset map for AMD MMHUB 3.0.2 hardware. It provides preprocessor constants for MMHUB register addresses, organized by hardware address block comments, so driver code can refer to stable symbolic register names instead of embedding numeric offsets directly.

The file is declarative only: it has an include guard, copyright/license text, address block annotations, and `#define` entries. There are no functions, inline helpers, types, conditionals, or runtime decisions.

## Important APIs/Data Structures

The exported API is the macro namespace:

- `reg...` macros map a symbolic MMHUB register name to a hexadecimal register offset, for example `regDAGB0_RDCLI0`, `regPCTL_CTRL`, `regMMVM_L2_CNTL`, and `regMMMC_VM_FB_LOCATION_BASE`.
- Matching `reg..._BASE_IDX` macros map each register symbol to base index `0`. These are consumed by AMDGPU register access helper patterns that pair a register offset with a base index.
- The include guard `_mmhub_3_0_2_OFFSET_HEADER` prevents duplicate macro definitions in a translation unit.

The file contains 673 register offset macros and 673 corresponding `_BASE_IDX` macros. The register map is split into these address blocks:

- `mmhub_dagbdec`, base address `0x68000`, covering DAGB read/write client, virtual channel, pending, credit, SDP, and per-slice registers.
- `mmhub_pctldec`, base address `0x68e00`, covering PCTL control, deep sleep, register save, RENG, status, and performance counter registers.
- `mmhub_l1tlb_mmvml1pfdec`, `mmhub_l1tlb_mmvml1pldec`, and `mmhub_l1tlb_mmvml1prdec`, base addresses `0x69600`, `0x69670`, and `0x69690`, covering L1 TLB status and performance counter registers.
- `mmhub_mmutcl2_mmvml2pfdec`, base address `0x69a00`, covering VM L2 control, status, fault handling, invalidation, parity, cache dump, bank selection, and credit-safety registers.
- `mmhub_mmutcl2_mmvml2vcdec`, base address `0x69b00`, covering VM contexts 0-15, invalidation engines, page table base/start/end pairs, and per-context PTE cache fragment sizing.
- `mmhub_mmutcl2_mmvml2pldec` and `mmhub_mmutcl2_mmvml2prdec`, base addresses `0x69e90` and `0x69ee0`, covering L2 and UTCL2 performance counter configuration and result registers.
- `mmhub_mmutcl2_mmvmsharedhvdec`, base address `0x69f30`, covering per-VF framebuffer size/offset registers.
- `mmhub_mmutcl2_mmvmsharedpfdec`, base address `0x6a140`, covering framebuffer offset, system aperture defaults, memory power, cacheable/local address ranges, clock gating, no-allocate control, harvest bypass, and group fault status.
- `mmhub_mmutcl2_mmvmsharedvcdec`, base address `0x6a1b0`, covering framebuffer location, AGP aperture, system aperture bounds, and L1 TLB control.
- `mmhub_mmutcl2_mmvml2pspdec`, base address `0x6a850`, covering translation bypass, GPUVA VMID translation assist, and translation fault control registers.

## Control Flow

There is no runtime control flow. Inclusion is controlled only by the C preprocessor include guard. Once included, every macro is available unconditionally to the including compilation unit.

The practical control flow is external: AMDGPU code includes this offset header, combines the register offset and `_BASE_IDX` constants with register access macros, and then executes hardware reads/writes elsewhere. This file does not perform those accesses itself.

## Dependencies

This header has no `#include` dependencies and does not require local types, structs, enums, or functions. Its only dependency is the broader AMDGPU register-header convention that expects symbolic `reg*` offset macros and `reg*_BASE_IDX` companions.

The block comments provide hardware layout context but are not consumed by the compiler. Any semantic interpretation of bit fields must come from paired mask/shift headers or hardware documentation outside this file.

## Integration Points

The primary integration point is AMDGPU MMHUB initialization, memory-management, fault-handling, virtualization, power-management, and performance-counter code for ASICs that use the MMHUB 3.0.2 register layout. Typical consumers include code that:

- Programs MMHUB VM context registers and page table address ranges.
- Issues or polls VM invalidation engine requests and acknowledgements.
- Configures L1/L2 TLB behavior, translation bypass, fault control, and protection-fault reporting.
- Configures MMHUB clock gating, deep sleep, power control, and register save behavior.
- Reads MMHUB performance counters and status registers.
- Handles SR-IOV or VF-related framebuffer aperture sizing through the per-VF register series.

The file is also integrated with generated register mask/shift headers for the same hardware generation. This offset header identifies where a register lives; companion headers normally identify fields within the register value.

## Risks

The highest risk is silent hardware misprogramming if any numeric offset or register name diverges from the ASIC register specification. Because these macros are compile-time constants, incorrect values can still compile cleanly while causing reads/writes to target the wrong MMIO register.

The repeated indexed families are another risk area. Context, invalidation engine, VF, RDCLI/WRCLI, and performance-counter sequences rely on consistent numbering. Missing or shifted entries in one series could break loops or table-driven code that assumes contiguous hardware layout.

All `_BASE_IDX` values are `0`. That is consistent within this file, but code shared with other register maps may rely on base-index differences. Accidentally changing these macros, or mixing this header with a different MMHUB generation's masks, would be difficult to detect through syntax checks alone.

Reserved registers such as `regPCTL_RESERVED_*` are exposed as normal offsets. Callers must know whether a reserved symbol is safe to access on the target hardware.

## Test/Build Signals

A basic build signal is successful compilation of AMDGPU code that includes this header: macro spelling, include guard syntax, and duplicate-definition issues would surface during compile.

More meaningful validation requires hardware-aware checks:

- Compare the generated offsets against the authoritative MMHUB 3.0.2 register database.
- Build AMDGPU configurations for ASICs using MMHUB 3.0.2 and verify there are no unresolved register symbols.
- Run boot, GPU memory-management, VM fault, suspend/resume, SR-IOV, and performance-counter tests on matching hardware.
- Exercise MMHUB register read/write paths with debugfs or driver diagnostics where available, especially around VM context setup and invalidation engines.

This research pass inspected only `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h` and did not edit any checklist entries.
