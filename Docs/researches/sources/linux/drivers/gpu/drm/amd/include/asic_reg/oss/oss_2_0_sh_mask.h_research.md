# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_0_sh_mask.h

## Purpose

This header defines OSS 2.0 register bitfield masks and shifts. It is the companion to `oss_2_0_d.h`, providing field-level metadata for the register addresses in that file.

The file covers a broad OSS 2.0 hardware surface: IH VMID/PASID LUTs, interrupt rings, advanced-fault controls, SEM mailbox/status/EDC controls, SRBM status/reset/debug/perf controls, secure/client indexed registers, XDMA master/slave controls, SDMA0/SDMA1 engine controls and ring contexts, and HDP/HDP_XDP host-data-path and peer-to-peer controls.

## Important APIs/Data Structures

- Every public item is a preprocessor constant using `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- IH fields include VMID LUT PASID fields, ring enable/size/writeback/overflow controls, read/write pointer offsets, interrupt control watermarks, level/status bits, performance selectors, and advanced fault watermark/drop/wait fields.
- SEM fields include MC request swap/credit fields, per-client request urgency/translation fields for SDMA/UVD/VCE/ACP/CPG/CPC, status pending/busy bits, EDC disable, mailbox side/host ports, and mailbox client routing.
- SRBM fields include control timeouts, GFX context routing fields, status and status2 request/busy bits, CAM remapping fields, soft reset bits across many blocks, debug and snapshot fields, read-error requester bits, interrupt ack/status/mask, clock enable delays, and perf counters.
- XDMA fields include slave enable/activity/read latency/nack/buffer/rate controls, channel controls, master pipe command/dimension/address/cache/channel/perf fields, memory overflow/underflow controls, urgent controls, nack status, and latency test controls.
- SDMA fields include per-engine microcode address/data, clock and power controls, command/credit/interrupt controls, chicken bits, tiling/hash settings, semaphore timers, status registers, perf counters, freeze/quantum controls, EDC, and repeated GFX/RLC0/RLC1 ring/IB/context/doorbell/virtual-address fields.
- HDP/HDP_XDP fields include host path cache/write-combine controls, nonsurface layout/prefetch/flags, MEMIO send/op/strobe/error fields, D2H flush and BAR update fields, P2P BAR/mailbox address validity, MC configuration, write-combine timers, clock gating, busy/sticky/debug fields, and high address nibbles for BARs.
- The file contains no structs, enums, functions, or inline helpers.

## Control Flow

There is no executable control flow. The include guard `OSS_2_0_SH_MASK_H` is the only compile-time control structure. Driver code expands these constants when building bitfield values or decoding register reads.

Typical use is:

1. Read or prepare a register value addressed by a macro from `oss_2_0_d.h`.
2. Use a `*_MASK` macro to isolate or clear a field.
3. Use the matching `*__SHIFT` macro to align the field value.
4. Commit the value through the AMDGPU register access layer.

## Dependencies

- This header has no direct `#include` dependencies.
- Practical use depends on the address definitions in `oss_2_0_d.h`.
- It assumes AMDGPU helper conventions for mask/shift bitfield operations.
- The constants are bound to OSS 2.0 hardware and should not be mixed with other generation headers unless the caller explicitly handles generation differences.

## Integration Points

- IH setup and interrupt handling use fields such as `IH_RB_CNTL__RB_ENABLE`, `IH_RB_CNTL__RB_SIZE`, `IH_CNTL__ENABLE_INTR`, `IH_RB_WPTR__RB_OVERFLOW`, `IH_STATUS__RB_IDLE`, and VMID LUT `PASID` fields.
- SEM and mailbox routing use `SEM_MCIF_CONFIG`, `SEM_STATUS`, `SEM_MAILBOX_CLIENTCONFIG`, `SEM_MAILBOX`, `SEM_MAILBOX_CONTROL`, and `SEM_CHICKEN_BITS` fields.
- SRBM reset and status handling uses `SRBM_SOFT_RESET`, `SRBM_STATUS`, `SRBM_STATUS2`, `SRBM_READ_ERROR`, `SRBM_INT_*`, `SRBM_DEBUG`, and `SRBM_DEBUG_SNAPSHOT` field definitions.
- SDMA initialization and queue management use per-engine `SDMA0_*` and `SDMA1_*` fields for clocks, credits, traps, ring enable/size/swap/writeback, IB controls, polling addresses, doorbells, context status, VM settings, and watermarks.
- XDMA transfer paths use master/slave control, urgent, address, command, channel dimension/start, overflow/underflow, nack status, and perf measurement fields.
- HDP and HDP_XDP paths use fields for cache invalidation, MEMIO command/status, nonsurface layout, P2P BAR/mailbox configuration, D2H flush, sticky status, busy bits, and debug registers.

## Risks

- Field definitions are untyped integer macros. Callers must bound values before shifting and must use the correct register/mask pair.
- The file contains repeated structures for SDMA0/SDMA1 and GFX/RLC0/RLC1 contexts. Mechanical edits can easily update one context and miss its parallel counterpart.
- Some generated names include duplicated wording such as `*_MASK_MASK`, which may look wrong but is part of the exported macro interface.
- Reserved full-register masks for secure/client registers should not be interpreted as safe public bitfields.
- Generation mismatches can compile successfully because names overlap with OSS 1.0, but bit positions and available fields differ.
- Large write-one-to-clear and status fields, such as sticky/status/nack/error bits, require careful read-modify-write behavior from consumers.

## Test/Build Signals

- Build signal: OSS 2.0 AMDGPU code compiles when expected field names are present.
- Preprocessor signal: include guard `OSS_2_0_SH_MASK_H` prevents duplicate definitions.
- Static consistency signal: register names in this file should align with address names from `oss_2_0_d.h`, especially for large repeated SDMA and XDMA families.
- Runtime signal: successful interrupt delivery, SDMA0/SDMA1 ring and IB operation, XDMA transfer behavior, SEM mailbox operation, SRBM reset/status handling, and HDP/HDP_XDP flush/MEMIO/P2P operations validate these masks in hardware.
- There are no direct unit tests for the header; validation is by compile-time macro resolution and hardware integration tests.
