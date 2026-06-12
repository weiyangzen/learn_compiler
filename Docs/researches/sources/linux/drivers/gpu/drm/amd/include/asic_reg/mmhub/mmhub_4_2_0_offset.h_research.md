# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_4_2_0_offset.h

## Purpose

This generated AMDGPU register header publishes MMHUB 4.2.0 register offsets for the DRM driver. The file is data-only: it contains a license block, an include guard, address-block comments, and preprocessor macros mapping symbolic register names to numeric offsets and base-index selectors.

The covered hardware windows are MMHUB DAGB, MM CANE, MMUTCL2 shared VM state, MM VM L2 state, ATC L2 state, performance counters, invalidate engines, per-context page-table ranges, PCIe/ATS/host mapping controls, PSP-facing IOMMU controls, and framebuffer offset state.

## Important APIs/Data Structures

- Include guard: `_mmhub_4_2_0_OFFSET_HEADER` prevents duplicate macro definitions.
- Register offset macros use the `reg...` naming form, for example `regMMVM_L2_CNTL`, `regMMVM_CONTEXT0_CNTL`, `regMMVM_INVALIDATE_ENG0_REQ`, and `regMMMC_VM_FB_OFFSET`.
- Each register offset has a companion `_BASE_IDX` macro. Most MMUTCL2/MMVM/ATC registers use base index `2`; the DAGB and MM CANE entries use base index `1`.
- Address-block comments identify 15 register windows and their hardware base addresses, including `mmhub_mmutcl2_mmvml2pfdec` at `0x66090`, `mmhub_mmutcl2_mmvml2vcdec` at `0x66440`, and `mmhub_mmutcl2_mmvmsharedhvdec` at `0x667e0`.
- Repeated register families expose indexed hardware resources: 16 VM contexts, 18 invalidate engines, VM L2 performance counter configuration entries, ATC L2 performance counters, and per-context page-table base/start/end address pairs.

## Control Flow

There is no executable control flow in this header. Its logical flow follows the hardware register map:

1. Small non-MMUTCL2 windows define DAGB and MM CANE control offsets.
2. Shared MMUTCL2 PF state defines system aperture defaults, clock-gating controls, active function id state, and group fault status.
3. VM L2 PF state defines L2 control/status, invalidation control, protection-fault controls/status/address registers, cache/parity controls, bank selection, credit-safety registers, and interrupt controls.
4. Performance counter blocks define low/high result registers and per-counter configuration registers for VM L2, MMUTCL2, and ATC L2.
5. Shared VM virtual-client state defines framebuffer, AGP, and system-aperture location registers.
6. VM L2 virtual-client state defines context controls, invalidate engine semaphore/request/ack/range registers, per-context page-table base/start/end address registers, and per-context PTE cache fragment-size registers.
7. Later shared and hypervisor-visible windows define PCIe atomic support, ATS, NB MMIO/DRAM limits, steering, virtualization reset, XGMI, host mapping, cacheable/local/LPDDR address ranges, APT control, and harvest bypass groups.
8. Final ATC and PSP-facing windows define ATC L2 controls/status/cache data and IOMMU/framebuffer offset registers.

## Dependencies

This header depends only on the C preprocessor. It does not include other headers and does not define C types, inline functions, enums, or storage.

Consumers need AMDGPU register-access infrastructure that knows how to combine a `reg...` offset with its `_BASE_IDX` selector. Code that needs individual bitfields also needs a matching source of shift/mask definitions for these register names, because this file supplies offsets only.

## Integration Points

- AMDGPU MMHUB setup code can use the VM aperture and framebuffer location macros when programming GPU-visible memory windows.
- VM fault handling and diagnostics integrate through the `regMMVM_L2_PROTECTION_FAULT_*`, `regMMVM_DUMMY_PAGE_FAULT_*`, and `regMMUTCL2_GROUP_RET_FAULT_STATUS` offsets.
- TLB/cache invalidation paths integrate through `regMMVM_INVALIDATE_CNTL` and the 18 invalidate-engine semaphore, request, acknowledgement, and address-range register groups.
- Per-VM-context programming uses the context control, page-table base, page-table start, page-table end, and PTE fragment-size macro families for contexts 0 through 15.
- Power, clock, and performance paths use clock-gating, busy-control, cache-dump, credit-safety, and performance counter macros for VM L2, MMUTCL2, and ATC L2.
- Virtualization and host/PCIe integration use ATS, PCIe atomic support, NB MMIO/DRAM limit, XGMI, GPUIOV, host mapping, and virtual reset macros.
- PSP or security-facing initialization can reference the IOMMU control, IOMMU performance optimization, and VM framebuffer offset registers near the end of the file.

## Risks

- The file is generated hardware ABI data. A wrong offset or `_BASE_IDX` value would compile cleanly while directing reads or writes to the wrong register aperture.
- The register families are large and repetitive. Driver code can easily mix context numbers, invalidate engine numbers, low/high halves, base/start/end pairs, or result/configuration registers.
- `_BASE_IDX` values are not uniform across the file. DAGB/MM CANE use base index `1`, while the MMUTCL2/MMVM/ATC ranges use `2`; assuming a single base index would break some accesses.
- The header exposes only offsets. Using these macros without the correct field masks, shifts, access ordering, and hardware sequencing can cause subtle MMU, VM fault, cache invalidation, or virtualization failures.
- The address-block comments are the only local grouping metadata. Mechanical edits that reorder or rename macros could hide hardware-map mismatches until runtime.

## Test/Build Signals

- Compile coverage validates the include guard and the spelling of macros that are actually referenced by built driver code.
- There are no unit tests, assertions, or generated self-checks in the header itself.
- Practical validation requires AMDGPU build coverage plus hardware or emulator testing of MMHUB initialization, VM context programming, page-table invalidation, protection-fault reporting, performance counter access, and virtualization/ATS paths.
- Static review can check that every offset macro has a matching `_BASE_IDX` macro and that repeated register families remain numerically ordered, but this source file does not perform those checks itself.
