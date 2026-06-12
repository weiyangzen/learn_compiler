# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_offset.h

## Purpose

This header is an ASIC register offset map for the AMDGPU MMHUB 3.0.0 block. It gives symbolic C preprocessor names for MMHUB register offsets and their register-base selector indices, allowing driver code to address hardware registers by stable names instead of hard-coded numeric offsets.

The file is data-only: it contains the license header, an include guard, comments that group offsets by hardware address block, and `#define` constants. It does not contain executable code, inline helpers, structs, enums, or bitfield definitions.

## Important APIs and Data Structures

The public interface is the macro namespace exported by the header:

- `reg...` macros define register offsets relative to the MMHUB register base selected elsewhere by the AMDGPU register-access layer.
- `reg..._BASE_IDX` macros define the base-index selector for the corresponding register. In this file every `_BASE_IDX` value is `0`.
- `_mmhub_3_0_0_OFFSET_HEADER` is the include guard that prevents duplicate preprocessing definitions.

The file defines 709 register-offset macros and 709 matching `_BASE_IDX` macros. The offsets are organized into address-block comments with explicit hardware base addresses:

- `mmhub_dagbdec` at `0x68000`
- `mmhub_pctldec` at `0x68e00`
- `mmhub_l1tlb_mmutcl1pfdec` at `0x69600`
- `mmhub_l1tlb_mmutcl1pldec` at `0x69670`
- `mmhub_l1tlb_mmutcl1prdec` at `0x69690`
- `mmhub_mmutcl2_mmatcl2dec` at `0x69b00`
- `mmhub_mmutcl2_mmvml2pfdec` at `0x69c00`
- `mmhub_mmutcl2_mmvml2vcdec` at `0x69d00`
- `mmhub_mmutcl2_mmvml2pldec` at `0x6a090`
- `mmhub_mmutcl2_mmvml2prdec` at `0x6a0e0`
- `mmhub_mmutcl2_mmvmsharedhvdec` at `0x6a130`
- `mmhub_mmutcl2_mmvmsharedpfdec` at `0x6a340`
- `mmhub_mmutcl2_mmvmsharedvcdec` at `0x6a3b0`
- `mmhub_mmutcl2_mmatcl2pfcntrdec` at `0x6a400`
- `mmhub_mmutcl2_mmatcl2pfcntldec` at `0x6a420`
- `mmhub_mmutcl2_mmvml2pspdec` at `0x6aa50`
- `mmhub_mmutcl2_mml2tlbpspdec` at `0x6aa80`
- `mmhub_mmutcl2_mmatcl2pspdec` at `0x6aa90`
- `mmhub_mmutcl2_mml2tlbpfdec` at `0x6aac0`
- `mmhub_mmutcl2_mml2tlbpldec` at `0x6ab00`
- `mmhub_mmutcl2_mml2tlbprdec` at `0x6ab20`

Major macro families include DAGB read/write client controls (`regDAGB0_RDCLI*`, `regDAGB0_WRCLI*`), DAGB pending and credit registers, MMHUB page-control registers (`regMMEA*`, `regMMGCEA*`, `regMMGCUTCL2*`, `regMMVML2*`), L1 TLB controls and performance counters (`regMMUTCL1_*`), ATC/L2 controls (`regMM_ATC_L2_*`, `regMM_ATC_L2_DEBUG_*`), VM L2 cache controls and contexts (`regMMVM_L2_*`, `regMMVM_CONTEXT*`), shared virtual-memory aperture registers (`regMMMC_VM_*`), PSP-facing controls, translation-assist registers, and L2 TLB performance-counter registers (`regMML2TLB_*`).

## Control Flow

There is no runtime control flow in this header. Its only compile-time flow is the include guard:

1. If `_mmhub_3_0_0_OFFSET_HEADER` is not defined, define it.
2. Expose all register-offset and base-index macros.
3. Close the guard with `#endif`.

Any behavioral flow involving these registers is implemented by source files that include this header and pass the macros to AMDGPU register read/write helpers. This header only supplies the numeric constants those call sites consume.

## Dependencies

The file has no `#include` directives and therefore no direct C header dependencies. It depends on the consuming build environment to provide the MMIO/register-access macros or functions that understand AMDGPU `reg...` and `reg..._BASE_IDX` pairs.

Its generated naming and layout imply coordination with companion ASIC register headers, usually including masks/shift headers for bitfield interpretation and driver source files that know the MMHUB 3.0.0 register base layout. The comments' base addresses are descriptive metadata; the usable interface remains the offset macros.

## Integration Points

This header integrates with AMDGPU MMHUB support for hardware generation 3.0.0. Typical integration points are:

- Register-access wrappers that combine `regFOO` and `regFOO_BASE_IDX` to compute an MMIO address.
- MMHUB initialization and programming paths that set up VM apertures, L1/L2 TLB behavior, page tables, ATC behavior, clock gating, interrupt/fault behavior, and security or PSP-facing translation controls.
- Debug and performance-monitoring code that reads or configures `*_PERFCOUNTER_*`, `*_DEBUG_*`, status, fault, and pending registers.
- SR-IOV or virtualization paths that use virtual-function aperture registers such as `regMMMC_VM_FB_SIZE_OFFSET_VF0` through `regMMMC_VM_FB_SIZE_OFFSET_VF15`.

Because this file only contains offsets, consumers must pair it with the correct ASIC generation. Including the wrong offset header for a device would compile cleanly but target the wrong hardware registers.

## Risks

The main risk is silent hardware misprogramming. These constants are plain macros, so the compiler cannot validate that a given register name is appropriate for a device, firmware state, privilege level, or bitfield layout.

Specific risks include:

- A wrong offset value can redirect a read or write to an unrelated register.
- A missing or stale macro can force users to duplicate numeric constants elsewhere.
- All `_BASE_IDX` values are `0`; if future address-space changes require a different base index, existing call sites would not fail at compile time.
- The block comments list base addresses, but the offset values are the macros actually used by C code. Manual edits that update one but not the other would create misleading documentation.
- Register naming is dense and hardware-specific, so review mistakes are easy when changing generated files by hand.

## Test and Build Signals

The file should be validated primarily through build coverage of AMDGPU code paths that include MMHUB 3.0.0 headers. Since it is preprocessor data, successful compilation checks macro spelling, duplicate definitions inside one translation unit, and include-guard correctness.

Useful signals include:

- A kernel or module build that covers AMDGPU MMHUB 3.0.0 support.
- Static preprocessing checks for the expected count and pairing of `reg...` and `reg..._BASE_IDX` macros.
- Hardware or emulator smoke tests that initialize MMHUB, configure VM apertures, service translation faults, and read performance counters on devices using this register map.
- Review against the authoritative ASIC register source, because normal unit tests cannot prove that numeric register offsets match the hardware specification.
