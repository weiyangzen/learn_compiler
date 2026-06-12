# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_6_0_0_sh_mask.h

## Purpose

This header defines bit shifts and masks for the AMD OSSSYS 6.0.0 register block, specifically the interrupt handler (IH) and SEM mailbox register fields. It is a generated-style hardware description header: it contains no functions, executable control flow, or type definitions, only preprocessor constants that let driver code pack, unpack, and test fields inside 32-bit MMIO registers.

The constants cover IH VMID-to-PASID lookup entries, interrupt cookie records, primary and ring1 ring-buffer control, read/write pointers, writeback addresses, doorbell offsets, retry CAM acknowledgement, version/status/performance registers, DSM match filtering, interrupt flood/storm controls, credit/error reporting, memory power controls, MSI storm filtering, SEM mailbox fields, client configuration, client ID remapping, chicken bits, and interrupt-drop match fields.

## Important APIs/Data Structures

The public interface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field's bit mask in the register word.

Important register families include:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and `IH_VMID_0_LUT_MM` through `IH_VMID_15_LUT_MM`, each exposing a 16-bit `PASID` field.
- `IH_COOKIE_0` through `IH_COOKIE_7`, which describe interrupt-cookie metadata such as `CLIENT_ID`, `SOURCE_ID`, `RING_ID`, `VM_ID`, timestamp fragments, PASID, PASID source, and 128 bits of context ID split across several registers.
- `IH_RB_CNTL`, `IH_RB_BASE`, `IH_RB_BASE_HI`, `IH_RB_RPTR`, `IH_RB_WPTR`, and write-pointer address/doorbell registers for the primary IH ring buffer.
- `IH_RB_CNTL_RING1`, `IH_RB_BASE_RING1`, `IH_RB_BASE_HI_RING1`, `IH_RB_RPTR_RING1`, `IH_RB_WPTR_RING1`, and `IH_DOORBELL_RPTR_RING1` for the second IH ring.
- `IH_STATUS`, `IH_RB_STATUS`, `IH_VF_RB_STATUS*`, and `IH_VF_RB1_STATUS*` for global and per-VF ring status, full/drain/overflow state, interrupt-line state, and memory power gating state.
- `IH_DSM_MATCH_*`, `IH_INT_DROP_*`, `IH_STORM_CLIENT_LIST_CNTL`, `IH_MSI_STORM_*`, and `IH_LIMIT_INT_RATE_CNTL` for interrupt filtering, dropping, rate limiting, flood control, and storm handling.
- `IH_CLIENT_CFG*`, `IH_RING1_CLIENT_CFG_*`, `IH_CID_REMAP_*`, and `IH_CHICKEN` for client routing, remapping, interface selection, firewall/protection, and debug trigger enables.
- `SEM_MAILBOX`, `SEM_MAILBOX_CLEAR`, and reserved `*_REGISTER_LAST_PART*` markers.

There are no C structures; the data structure represented by this file is the hardware register layout itself.

## Control Flow

This file has no runtime control flow. The only compile-time flow is the include guard `_osssys_6_0_0_SH_MASK_HEADER`.

Driver code is expected to combine these constants with register read/write helpers. A typical usage pattern is:

1. Read or build a 32-bit register value.
2. Clear a field with `<FIELD>_MASK`.
3. Shift a new field value by `<FIELD>__SHIFT`.
4. Mask and write the result to the matching MMIO register.

For status paths, code reads a register and tests one or more `_MASK` constants directly.

## Dependencies

This header has no `#include` directives and no dependency on local C declarations. Its practical dependencies are external:

- Matching OSSSYS 6.0.0 offset definitions are required elsewhere so callers know which MMIO register each mask applies to.
- AMDGPU register access helpers and common bitfield helpers, if used by consumers, provide the actual MMIO read/write operations.
- Hardware/firmware documentation or generated register databases are the authority for the numeric values.

Because the macros are global preprocessor symbols, they depend on include guards and consistent versioned include selection to avoid collisions with other ASIC revisions.

## Integration Points

This header integrates with AMDGPU OSS/IH code that configures interrupt rings and decodes interrupt records for OSSSYS 6.0.0-class hardware. Likely integration surfaces include:

- IH ring setup, where `IH_RB_CNTL` fields enable the ring, set ring size, select memory controller space/VMID, enable write-pointer writeback, and clear overflow/page state.
- Interrupt processing, where `IH_COOKIE_*`, `IH_LAST_INT_INFO*`, and VMID LUT fields identify client/source/ring/VM/PASID/context information.
- Virtualization and SR-IOV paths, where `IH_VF_RB_STATUS*`, `IH_VF_RB1_STATUS*`, `IH_ACTIVE_FCN_ID`, client configuration, and interrupt-drop fields help manage or diagnose per-VF interrupt routing.
- Reliability and throttling paths, where flood, storm, retry CAM, rate-limit, credit, and MMHUB error fields report or mitigate excessive or failed interrupt traffic.
- Power-management paths, where `IH_CLK_CTRL`, `IH_MEM_POWER_CTRL`, `IH_MEM_POWER_CTRL2`, and status power-gated fields coordinate IH-related memory and clock behavior.

## Risks

- Numeric masks and shifts are hardware contracts. A one-bit error can silently program the wrong field, corrupt ring setup, hide overflows, or break interrupt routing.
- Register fields are revision-specific. Reusing this OSSSYS 6.0.0 mask header with a different offset or mask revision can produce valid C code with invalid hardware behavior.
- Many fields are dense single-bit client maps, such as `IH_INT_FLAGS`, `IH_CLIENT_CREDIT_ERROR`, and `IH_CREDIT_STATUS`; copy/paste or generated-data drift can misattribute errors to the wrong client.
- Some names encode reserved fields and last-register markers. Consumers should not infer writable behavior from reserved masks.
- Pointer fields have alignment-sensitive shifts and masks, such as ring read/write pointers and writeback address low bits. Incorrect alignment handling can break ring pointer accounting.

## Test/Build Signals

Build coverage comes from compiling AMDGPU code that includes this header for OSSSYS 6.0.0 hardware support. Useful signals include:

- Preprocessor/compiler success with no macro redefinition conflicts against other ASIC register headers.
- Successful build of IH setup and interrupt decode code paths that reference these macros.
- Runtime smoke tests on matching hardware showing IH ring initialization, interrupt delivery, ring pointer updates, and overflow/flood status handling.
- SR-IOV or VF-focused tests, where available, validating per-VF status and interrupt-drop/client-remap behavior.
- Static comparison against the generated register source or hardware spec to catch mask/shift drift.
