# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h

## Purpose

This header records default register values for the AMD MMHUB 2.3.0 block. It is a generated-style ASIC register header: every exported symbol is a preprocessor macro ending in `_DEFAULT`, and the values are 32-bit hexadecimal reset/default settings for MMHUB sub-block registers.

The file is guarded by `_mmhub_2_3_0_DEFAULT_HEADER` and contains no functions, inline helpers, structs, enums, or executable control logic. Its value is as a compile-time catalog that lets AMDGPU register programming code refer to symbolic reset values instead of embedding raw constants directly.

## Important APIs/Data Structures

The public surface is the macro namespace itself:

- `mmDAGB0_*_DEFAULT` covers DAGB read/write client defaults, arbitration/control registers, burst and lazy-timer defaults, virtual-channel controls, credit controls, pending flags, FIFO status defaults, and perfcounter defaults.
- `mmMMEA0_*_DEFAULT` covers the MMEA decoder defaults, including DRAM and IO client-to-group maps, group-to-VC maps, priority aging/queueing/fixed/urgency values, address normalization, DRAM address decode, SDP arbitration, error/status registers, clock-gating, and always-on miscellaneous state.
- `mmPCTL_*_DEFAULT` covers MMHUB power/control defaults, deepsleep controls, slice busy/deepsleep permissions, register engine controls, state-save ranges/exclusion sets, status, reserved registers, and perfcounter defaults.
- `mmMMMC_VM_MX_L1_*_DEFAULT` covers L1 TLB status/perfcounter defaults plus TLS0 controls, per-stream start/end address pairs, invalidation request state, and protection/IOMMU fault status defaults.
- `mmMM_ATC_L2_*_DEFAULT`, `mmMMVM_L2_*_DEFAULT`, `mmMMUTCL2_*_DEFAULT`, and `mmMML2TLB_*_DEFAULT` cover ATC/L2 MMU control, VM L2 control, protection-fault, cache, invalidation, clock-gating, TLB status, and perfcounter defaults.
- `mmMMVM_CONTEXT*_*_DEFAULT` covers VM context control, per-PFVF PTE-cache fragment sizes, context page-table base/start/end address pairs, and reserve registers for contexts 0 through 15.
- `mmMMVM_INVALIDATE_ENG*_*_DEFAULT` covers invalidate engine state for engines 0 through 17: semaphore, request, acknowledge, address range, and reserve defaults.
- `mmMMMC_VM_FB_SIZE_OFFSET_VF*`, `mmMMVM_PCIE_ATS_CNTL_VF_*`, and related shared VM macros cover SR-IOV/virtual-function-facing frame-buffer offset and ATS/IOMMU defaults for VFs 0 through 31.

There are no C data structures in this file. The address-block comments provide the only organization metadata, grouping macros into hardware register blocks such as `mmhub_dagbdec`, `mmhub_mmea_mmeadec0`, `mmhub_pctldec`, L1 TLB decoder blocks, and several `mmhub_mmutcl2_*` blocks.

## Control Flow

There is no runtime control flow. Inclusion follows normal C preprocessor behavior:

1. The include guard prevents duplicate definition in one translation unit.
2. The compiler/preprocessor reads a flat list of `#define` constants.
3. Downstream code can use these macros when constructing register tables, reset paths, debug dumps, or hardware-init sequences.

The ordering is still meaningful for human and generator consumers because related register defaults are grouped by address block. Repeated numeric patterns, such as repeated read/write client defaults, context defaults, per-VF defaults, and invalidate-engine defaults, reflect replicated hardware register instances rather than loops in this header.

## Dependencies

This header has no `#include` dependencies and does not depend on types, functions, or macros from other headers. Its only language dependency is the C preprocessor.

The practical dependency is architectural: each macro name is useful only when paired with matching register address and field headers for MMHUB 2.3.0. This file supplies default values, not register offsets or bit masks. Consumers must obtain the actual register addresses and field encodings from companion ASIC register headers in the same generated register family.

## Integration Points

The integration point is AMDGPU MMHUB initialization and validation code that needs default constants for MMHUB 2.3.0 registers. Likely consumers include code that:

- initializes MMHUB DAGB arbitration, client routing, virtual channels, and credits;
- configures MMEA DRAM/IO arbitration and address decode defaults;
- programs or compares power-control and deepsleep-related PCTL state;
- sets up L1/L2 VM, TLB, ATC, context, protection-fault, and invalidation-engine state;
- handles SR-IOV or VF-specific default state for frame-buffer offsets and PCIe ATS controls;
- builds register-default tables for bring-up, reset, debug, or golden-register checks.

Because the header carries only constants, the calling code owns all sequencing, read-modify-write policy, masking, register access method, and hardware feature gating.

## Risks

- The constants are ASIC-version-specific. Using these MMHUB 2.3.0 defaults for another MMHUB generation could silently program incompatible values.
- The file does not encode bitfield meaning. A consumer that writes whole default values without applying the correct masks or without preserving runtime-programmed bits may clobber hardware state.
- Many replicated macros differ only by index. Mechanical edits or generator drift could create subtle mismatches across clients, contexts, VFs, streams, or invalidate engines.
- Several default values are nonzero control values, not inert placeholders. Examples include DAGB arbitration/credit values, MMEA priority/address-decode values, VM L2 control/protection defaults, and invalidate request defaults.
- Reserved and status-like registers appear alongside programmable controls. Consumers must distinguish comparison-only defaults from values that are safe to write.
- The header has no self-checking assertions tying the default macros to register offset macros, so stale companion headers or mismatched generation inputs would be caught only by build failures, hardware tests, or runtime validation.

## Test/Build Signals

- A compile signal is successful inclusion in C code without macro redefinition warnings or missing-symbol errors in downstream register tables.
- Preprocessor checks can verify that the include guard works and that expected default macros, such as `mmMMVM_L2_CNTL_DEFAULT`, `mmMMVM_CONTEXT0_CNTL_DEFAULT`, and `mmMMVM_INVALIDATE_ENG0_REQ_DEFAULT`, expand to numeric constants.
- Hardware-facing validation would compare register reset/readback values against these defaults where the relevant registers are readable and stable after reset.
- Driver bring-up tests should exercise MMHUB initialization, VM context programming, TLB invalidation, protection-fault handling, power-management transitions, and SR-IOV/VF paths when those consumers use this header.
- This research pass did not run a kernel build or hardware tests; the file is a macro-only header, so syntax risk is limited to malformed preprocessor definitions or accidental name/value drift.
