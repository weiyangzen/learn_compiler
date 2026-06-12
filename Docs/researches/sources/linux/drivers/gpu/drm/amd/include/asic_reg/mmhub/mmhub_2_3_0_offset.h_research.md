# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h

## Purpose

`mmhub_2_3_0_offset.h` is an AMDGPU ASIC register-offset header for the MMHUB 2.3.0 IP block. It exposes symbolic C preprocessor names for MMHUB memory-mapped registers and their register-base index so driver code can address the hardware by stable names instead of raw offsets. The file is data-only: it does not implement algorithms, callable functions, or policy.

The header is organized as register address blocks, each annotated with an `addressBlock` name and a hardware base address. The register macro values are offsets within AMDGPU's register-addressing scheme, while the companion `_BASE_IDX` macros identify the register aperture/base slot used by AMDGPU register access helpers.

## Important APIs/Data Structures

The public API is the set of `#define` constants guarded by `_mmhub_2_3_0_OFFSET_HEADER`.

- Register-offset macros use names such as `mmDAGB0_RDCLI0`, `mmMMEA0_ERR_STATUS`, `mmMMVM_L2_CNTL`, and `mmMMVM_INVALIDATE_ENG0_REQ`.
- Each register-offset macro is paired with a `_BASE_IDX` macro, for example `mmDAGB0_RDCLI0_BASE_IDX`, almost always set to `1`.
- The file contains 1,164 register-offset macros and 1,163 `_BASE_IDX` macros, plus the include guard macro. The unmatched count comes from the include guard definition, not from a missing register-base pair.
- The final register offset in the file is `mmMML2TLB_PERFCOUNTER_HI` at `0x0ac9`.

Major address blocks covered by this header include:

- `mmhub_dagbdec` at base address `0x68000`, covering DAGB read/write clients, virtual-channel controls, pending indicators, clock-gating controls, and credit controls.
- `mmhub_mmea_mmeadec0` at `0x68400`, covering MMEA status, fault, interrupt, and protection-related registers.
- `mmhub_pctldec` at `0x68e00`, covering MMHUB power/control and request-status registers.
- `mmhub_l1tlb_*` blocks at `0x69600` through `0x696c0`, covering L1 TLB performance, configuration, result, and virtual-channel controls.
- `mmhub_mmutcl2_*` blocks at `0x69b00` through `0x6ab20`, covering ATC/L2 TLB control, VM L2 controls, VM shared controls, VM invalidation engines, fault/status registers, page-table/cache controls, and performance counters.

## Control Flow

There is no runtime control flow in this file. The compiler only sees preprocessor constants after the include guard admits the header once per translation unit.

The practical flow is:

1. A C source or another register header includes `mmhub_2_3_0_offset.h`.
2. The preprocessor defines symbolic offsets and `_BASE_IDX` constants.
3. Driver code or register-access macros combine these constants with AMDGPU's register I/O helpers to read, write, poll, or program MMHUB hardware.

Because the file is generated-style data, ordering matters mainly for readability and traceability to the hardware register specification. It is not an execution order.

## Dependencies

The header has no `#include` directives and no direct type, function, or macro dependencies beyond the C preprocessor. Its effective dependencies are external conventions used by AMDGPU register code:

- Register names are expected to match names used by adjacent generated MMHUB headers, especially bitfield mask/shift headers and default-value headers for the same IP version.
- `_BASE_IDX` values are expected by AMDGPU register access helpers that select a base register aperture before applying the offset.
- The address-block comments and numeric offsets must remain consistent with the hardware specification for MMHUB 2.3.0.

## Integration Points

This header integrates with the AMDGPU DRM driver under `drivers/gpu/drm/amd` as part of the ASIC register-definition layer. It is typically consumed indirectly by IP-version-specific MMHUB code, GPU memory-management setup, VM/TLB invalidation paths, fault handling, interrupt handling, power/clock-gating setup, and debug/performance counter code.

Important integration surfaces include:

- DAGB client and virtual-channel registers used when routing MMHUB read/write traffic.
- VM L2 and shared control registers used by page table, cache, and virtual-memory setup logic.
- `mmMMVM_INVALIDATE_ENG*` registers used by TLB/cache invalidation sequences across multiple invalidate engines.
- Fault address/status and interrupt-control registers used when diagnosing or reporting memory-management faults.
- Performance counter configuration and result registers used by diagnostics or profiling paths.

Consumers must pair these offsets with compatible mask/shift definitions; this header alone only locates registers and does not describe bit meanings.

## Risks

The main risk is silent hardware misprogramming if any offset, register name, or `_BASE_IDX` value diverges from the MMHUB 2.3.0 register specification. Since these constants are compile-time macros, mistakes may build cleanly while producing bad register accesses at runtime.

Specific risks:

- Using this header for the wrong MMHUB IP version can target incompatible register layouts.
- Editing generated offsets manually can break synchronization with companion headers or upstream register databases.
- Missing or incorrect `_BASE_IDX` values can route register access through the wrong base aperture even when the numeric offset looks correct.
- Register names with repeated numeric patterns, especially `mmMMVM_INVALIDATE_ENG0` through `mmMMVM_INVALIDATE_ENG17`, are easy to mis-copy in consumer code.
- The header does not encode bit masks, field widths, reset values, volatility, access permissions, or side effects; consumers must not infer those from offset names alone.

## Test/Build Signals

There are no standalone unit tests for this header and no behavior to execute in isolation. The relevant build signal is successful compilation of AMDGPU driver translation units that include this MMHUB 2.3.0 register map.

Useful validation signals include:

- Preprocessor/compile success for AMDGPU configurations that select ASICs using MMHUB 2.3.0.
- No duplicate macro-definition warnings when combined with companion generated headers.
- Runtime GPU bring-up, VM setup, TLB invalidation, fault handling, and suspend/resume tests on hardware that uses this MMHUB version.
- Register read/write traces matching the documented MMHUB 2.3.0 address map, especially around VM L2 control and invalidate-engine registers.
