# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_4_2_sh_mask.h

## Purpose

This header defines bit shifts and bit masks for the AMD OSSSYS 4.4.2 register block, focused mainly on interrupt handler (IH) and semaphore (SEM) registers. It is a generated hardware contract file: consumers combine these `*_SHIFT` and `*_MASK` constants with register offsets from companion offset headers to read, write, and decode memory-mapped GPU registers without hard-coding bit positions in driver logic.

The file is guarded by `_osssys_4_4_2_SH_MASK_HEADER` and contains no functions, storage, or runtime code. Its value is in the exact macro names and hexadecimal bit layouts.

## Important APIs/Data Structures

The only API surface is preprocessor definitions. The dominant naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit index of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the 32-bit register word.

Major register families covered include:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and `IH_VMID_0_LUT_MM` through `IH_VMID_15_LUT_MM`, each exposing a 16-bit `PASID` field.
- `IH_COOKIE_0` through `IH_COOKIE_7`, describing interrupt cookie fields such as client ID, source ID, ring ID, VM ID, timestamp pieces, PASID source, and context ID pieces.
- Ring buffer controls and pointers: `IH_RB_CNTL`, `IH_RB_BASE`, `IH_RB_BASE_HI`, `IH_RB_RPTR`, `IH_RB_WPTR`, `IH_RB_WPTR_ADDR_HI`, `IH_RB_WPTR_ADDR_LO`, and parallel ring 1 definitions such as `IH_RB_CNTL_RING1`.
- Doorbell and retry-CAM controls: `IH_DOORBELL_RPTR`, `IH_DOORBELL_RETRY_CAM`, `IH_RETRY_CAM_ACK`, and `IH_RETRY_INT_CAM_CNTL`.
- Core IH status/control: `IH_VERSION`, `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`, performance monitor registers, DSM match registers, interrupt rate limiting, VF ring status, flood/storm status, interrupt flags, last interrupt info, scratch, credit, MMHUB, and memory power controls.
- Virtualization/client configuration: `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG`, `IH_CLIENT_CFG_INDEX`, `IH_CLIENT_CFG_DATA`, `IH_CLIENT_CFG_DATA2`, `IH_CID_REMAP_INDEX`, and `IH_CID_REMAP_DATA`.
- Interrupt drop filtering: `IH_INT_DROP_CNTL`, `IH_INT_DROP_MATCH_VALUE0`, `IH_INT_DROP_MATCH_VALUE1`, `IH_INT_DROP_MATCH_MASK0`, and `IH_INT_DROP_MATCH_MASK1`.
- SEM mailbox placeholders: `SEM_MAILBOX`, `SEM_MAILBOX_CLEAR`, and register-last markers.

There are no C structs or enums. The macros act as a register schema that driver code can pair with helpers such as mask/shift write macros, direct read-modify-write sequences, or generated register accessors.

## Control Flow

There is no executable control flow. The only compile-time flow is the include guard:

1. If `_osssys_4_4_2_SH_MASK_HEADER` is not defined, define it.
2. Expose the macro constants.
3. Close the guard with `#endif`.

Runtime behavior emerges in downstream code that uses these constants to program IH rings, decode interrupt entries, configure interrupt throttling/drop policy, manage VF/PF state, and inspect error or power-state registers.

## Dependencies

This file has no `#include` directives and no direct dependency on C types or helper macros. It implicitly depends on the OSSSYS 4.4.2 hardware register specification being correct and stable.

Practical consumers usually need a matching offset header for the same hardware generation, because this file only defines field positions and masks, not register addresses. It is also conventionally consumed together with AMDGPU register access helpers that know how to apply `BASE_IDX` and register offsets.

## Integration Points

The file integrates with AMDGPU display/GPU interrupt handling code by providing field definitions for:

- IH ring setup: enabling rings, choosing ring size, programming base addresses, writeback pointers, doorbell read pointers, VMID/MC space, snoop/read-only behavior, and overflow handling.
- Interrupt decoding: extracting client/source/ring/VMID/PASID/timestamp/context data from cookie and last-interrupt registers.
- Virtualization paths: tracking VF ring status, active function IDs, virtual reset requests, client configuration, VF ring selection, and client ID remapping.
- Reliability and diagnostics: reading status, flood/drop counters, credit errors, GPU IOV violation logs, cookie record violations, MMHUB errors, and interrupt flags.
- Power management: controlling and observing IH buffer, retry interrupt CAM, and PASID LUT memory power behavior.

Because the names are generated and architecture-specific, integration depends on exact macro spelling. Renaming or altering values breaks compile-time references or, worse, silently programs the wrong hardware bits.

## Risks

The main risk is register layout drift. If any mask or shift differs from the actual OSSSYS 4.4.2 hardware, downstream code may write reserved bits, miss status bits, misdecode interrupt metadata, or corrupt ring configuration.

Several fields encode security- or virtualization-sensitive state, including PASID, VMID, VF ID, PF/VF selectors, client ID remapping, register firewall controls, and IOV violation logs. Incorrect constants in these areas can affect isolation, interrupt routing, or error attribution.

Ring buffer fields are especially sensitive because offset masks are aligned and limited, such as read/write pointer offsets using bit 2 alignment. A bad mask or shift can cause lost interrupts, false overflow handling, or writes to invalid memory addresses.

The header uses `L`-suffixed constants, including values with bit 31 set. This is conventional in these AMD register headers, but consumers should avoid signed arithmetic assumptions and should use unsigned register-width types when composing values.

Generated files are also easy to modify mechanically without review. Local edits should be treated as hardware ABI changes, not style changes.

## Test/Build Signals

There are no standalone unit tests for this header. Useful signals are compile-time and integration-level:

- Kernel or subset builds that include AMDGPU OSSSYS 4.4.2 register users should compile without missing macro errors.
- Warnings around signed/unsigned bit operations, overflow, or macro redefinition would be meaningful.
- Runtime validation would come from IH initialization, interrupt delivery, overflow/flood handling, VF/PF interrupt routing, and GPU reset or suspend/resume paths on hardware using this register generation.
- Static inspection should verify that this shift/mask file is paired with the intended OSSSYS 4.4.2 offsets and not mixed with a different hardware generation.
