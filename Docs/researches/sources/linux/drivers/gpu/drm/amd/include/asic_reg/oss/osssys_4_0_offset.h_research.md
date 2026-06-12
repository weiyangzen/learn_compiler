# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_0_offset.h

## Purpose

`osssys_4_0_offset.h` is a generated AMDGPU register-offset header for the OSSSYS 4.0 register block. It maps symbolic OSS interrupt-handler (IH) and semaphore (SEM) register names to their MMIO offsets within the `osssys_osssysdec` address block, whose documented base address in the file is `0x4280`.

The file is not executable code. Its purpose is to let AMDGPU driver code reference hardware registers by stable macro names, while keeping raw offsets centralized in a generated ASIC header. It is paired with a shift/mask header, such as `osssys_4_0_1_sh_mask.h`, when code needs to address a register and manipulate specific fields inside it.

## Important APIs and Data Structures

The public API consists of preprocessor macros:

- `mm<REGISTER>`: register offset inside the OSSSYS block.
- `mm<REGISTER>_BASE_IDX`: base index for the register address space. Every listed register in this file uses base index `0`.

Important offset ranges and register groups include:

- `0x0000` through `0x001f`: `mmIH_VMID_*_LUT` and `mmIH_VMID_*_LUT_MM`, mapping interrupt VMIDs to PASIDs for normal and MM variants.
- `0x0020` through `0x0027`: `mmIH_COOKIE_*`, holding interrupt cookie words for client/source/ring/VM metadata, timestamp, PASID, and context ID.
- `0x0040` through `0x0043`: `mmSEM_REQ_INPUT_*`, semaphore request input words.
- `0x0080` through `0x0097`: IH ring buffer control, base, read pointer, write pointer, writeback address, and doorbell read-pointer registers for ring0, ring1, and ring2.
- `0x0098`: `mmIH_VERSION`.
- `0x00c0` through `0x00e5`: IH global control, status, performance counters, DSM match controls, interrupt rate/flood controls, clock control, flags, last interrupt info, scratch, credit and IOV/cookie violation diagnostics, and MMHUB error reporting.
- `0x0100` through `0x017f`: SEM global clock, UTC/UTCL2, MCIF, performance, status, mailbox, mailbox configuration, GPU IOV violation, outstanding threshold, and range terminator registers.
- `0x0180` through `0x019f`: IH virtualization, client configuration, client-ID remap, chicken/debug controls, MMHUB control, and range terminator registers.
- `0x01a0` through `0x01bf`: SEM virtualization, response address table entries for SDMA/UVD/VCE/ACP/ISP/VP8/GC clients, client-ID remap, atomic operation LUT, EDC configuration, chicken/debug controls, MMHUB control, and range terminator registers.

The `REGISTER_LAST_PART*` entries mark reserved/end locations for generated register parts and may be used by tooling or low-level validation code to understand the register block layout.

## Control Flow

There is no runtime control flow in the header. The only compile-time control flow is the include guard `_osssys_4_0_OFFSET_HEADER`.

The offset ordering describes how consuming driver code typically interacts with the hardware:

- Program VMID/PASID lookup tables before interrupts are associated with process address spaces.
- Decode or use IH cookie registers to understand interrupt metadata.
- Configure IH ring buffer registers before enabling interrupt delivery.
- Read IH status, flood, credit, and diagnostic registers during interrupt handling or fault analysis.
- Configure SEM clocks, UTCL2 translation, MCIF credits, mailbox routing, and response addresses before client blocks rely on semaphore services.
- Use virtualization and reset request registers for PF/VF state changes and SR-IOV flows.

## Dependencies

This header has no local `#include` dependencies. It depends on the AMDGPU register access infrastructure to combine:

- The base address for the OSSSYS block.
- The `mm...` offset macro.
- The matching `mm..._BASE_IDX` macro.
- Field definitions from a compatible shift/mask header when bit-level access is needed.

The file is generated from hardware register data and is tightly coupled to OSSSYS 4.0. Consumers must choose the offset header that matches the target ASIC generation and register block version.

## Integration Points

The main integration point is AMDGPU low-level MMIO code. Driver code includes this header and passes `mmIH_*` or `mmSEM_*` macros to register access helpers that know how to resolve base index `0` for the target device.

Common integration surfaces include:

- IH ring setup: `mmIH_RB_CNTL`, `mmIH_RB_BASE`, `mmIH_RB_BASE_HI`, `mmIH_RB_RPTR`, `mmIH_RB_WPTR`, and doorbell read-pointer registers.
- Interrupt diagnostics: `mmIH_STATUS`, `mmIH_INT_FLAGS`, `mmIH_LAST_INT_INFO*`, `mmIH_CLIENT_CREDIT_ERROR`, `mmIH_GPU_IOV_VIOLATION_LOG`, `mmIH_COOKIE_REC_VIOLATION_LOG`, and `mmIH_MMHUB_ERROR`.
- Interrupt storm and flood handling: `mmIH_INT_FLOOD_CNTL`, per-ring flood status registers, and `mmIH_STORM_CLIENT_LIST_CNTL`.
- Virtualization: `mmIH_ACTIVE_FCN_ID`, `mmIH_VIRT_RESET_REQ`, `mmSEM_ACTIVE_FCN_ID`, and `mmSEM_VIRT_RESET_REQ`.
- SEM client routing and mailbox setup: `mmSEM_MAILBOX_CLIENTCONFIG`, `mmSEM_MAILBOX`, `mmSEM_MAILBOX_CONTROL`, `mmSEM_RESP_*`, and client-ID remap registers.
- Memory and MMHUB integration: `mmSEM_UTC_*`, `mmSEM_MCIF_CONFIG`, `mmIH_MMHUB_CNTL`, and `mmSEM_MMHUB_CNTL`.

## Risks

The principal risk is using offsets with the wrong ASIC or register field header. The listed companion mask file is named 4.0.1, while this offset file is named 4.0; that may be intentional for compatible revisions, but consumers should verify generated-header pairing before relying on fields that are absent from the offset map.

Other risks include:

- Hard-coding raw offsets elsewhere, making future generated-header updates inconsistent.
- Assuming `_BASE_IDX` is always unimportant. It is `0` throughout this file, but register helpers may still require it for correct address-space selection.
- Treating `REGISTER_LAST_PART*` macros as normal configurable registers instead of layout/end markers.
- Programming IH ring registers out of order, which could expose interrupts before base addresses and pointers are valid.
- Reusing ring0-only offsets or writeback-address offsets for ring1/ring2 paths without checking whether those registers exist for the selected ring.

## Test and Build Signals

Because this is a generated macro header, build success is the first signal:

- The AMDGPU/kernel build succeeds when this offset header is included with the expected register access helpers.
- No macro redefinition or include-guard conflicts occur with neighboring ASIC headers.
- Code that references all expected `mmIH_*` and `mmSEM_*` names compiles for OSSSYS 4.0 targets.

Runtime validation on matching hardware should show:

- IH ring initialization can write/read the expected ring control, base, pointer, and status registers.
- Interrupt delivery works without unexpected overflow/flood status.
- SEM mailbox and response registers can be configured for the relevant clients.
- Virtualization tests can read and write active function and reset request offsets.
- Diagnostic reads from violation, credit, and MMHUB error registers return coherent values rather than bus faults or invalid-register behavior.

