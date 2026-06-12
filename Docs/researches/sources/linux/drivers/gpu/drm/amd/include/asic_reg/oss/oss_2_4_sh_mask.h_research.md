# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_2_4_sh_mask.h

## Purpose

This header defines bit masks and bit shifts for fields inside OSS 2.4 AMDGPU registers. It is the field-layout companion to `oss_2_4_d.h`: register address macros identify where to read or write, while this file identifies which bits inside those registers represent controls, status flags, counters, addresses, selectors, and configuration values.

The file is generated-style, declarative, and hardware-facing. It contains no functions. Its constants are used to compose register writes and decode register reads for IH, SEM, SRBM, SDMA, HDP, and related OSS blocks.

## Important APIs/Data Structures

The public interface is a flat set of paired macros:

- `REGISTER__FIELD_MASK` gives the bit mask for a field.
- `REGISTER__FIELD__SHIFT` gives the bit offset for the same field.

Important macro families include:

- `IH_*` fields for VMID-to-PASID LUT entries, interrupt ring buffer enable/size/pointers/writeback/overflow, interrupt control, level/status bits, performance counter controls, DSM match controls, and version.
- `SEM_*` fields for MC request swap/credits, per-client request controls, idle and mailbox-pending status, mailbox routing, mailbox enables, EDC disable, and miscellaneous pipeline behavior controls.
- `SRBM_*` fields for power-control requests, GFX index selection, read timeout, pending/busy status, soft reset bits for many hardware blocks, clock-enable timing, debug snapshots, read-error attribution, interrupt status/ack, firewall errors, domain addresses, virtual function controls, and performance counters.
- `SDMA*` fields for SDMA engine control/status, firmware address/data access, power and clock control, tiling/hash configuration, ring buffer control/base/read/write pointers, write pointer polling, indirect buffer control, skip/context/doorbell/preemption state, EDC, bus arbitration threshold, version/ID, and performance counters.
- `HDP_*` and `HDP_XDP_*` fields for host path control, non-surface aperture registers, prefetch, memory IO, outstanding requests, address configuration, peer-to-peer BAR/mailbox setup, direct-to-HDP flush/status lanes, busy/sticky/debug state, and upper BAR address bits.

These masks and shifts are often used with register constants from `oss_2_4_d.h` and value enums from `oss_2_4_enum.h`.

## Control Flow

There is no runtime control flow in this file. It supports register programming flow in consumers:

1. Read a register value using an `mm...` offset, or start from zero for a fresh write value.
2. Clear a field with `~REGISTER__FIELD_MASK`.
3. Insert a new value with `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD_MASK`.
4. Write the composed value back, or decode read data with `(reg & REGISTER__FIELD_MASK) >> REGISTER__FIELD__SHIFT`.

Status polling and reset logic commonly use the masks directly as boolean bits, while multi-bit controls use both mask and shift. Address fields often mask off low alignment bits, for example ring-pointer and writeback-address fields that start at bit 2.

## Dependencies

This header has only the include guard `OSS_2_4_SH_MASK_H` and no C type dependencies.

Its practical dependencies are:

- Exact alignment with the OSS 2.4 register offsets in `oss_2_4_d.h`.
- Exact alignment with enum encodings in `oss_2_4_enum.h` for fields that hold selector or format values.
- Consumer helper macros that understand the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention.

## Integration Points

The file is consumed by low-level register programming code throughout the AMDGPU driver:

- IH setup uses `IH_RB_CNTL__*`, `IH_RB_*__*`, `IH_CNTL__*`, and `IH_STATUS__*` to create and service the interrupt ring.
- SEM setup and diagnostics use `SEM_*__*` to configure MC credits, mailbox clients, mailbox enables, and idle/pending status.
- SRBM reset, status polling, virtual function handling, firewall diagnostics, and clock/debug controls use `SRBM_*__*`.
- SDMA initialization and ring scheduling use `SDMA0_*__*` and `SDMA1_*__*` to configure engines, queues, writeback, indirect buffers, doorbells, context state, and performance monitoring.
- HDP and XDP paths use `HDP_*__*` and `HDP_XDP_*__*` for flushes, host access windows, memory IO, peer-to-peer BAR configuration, busy/sticky status, and debug access.

## Risks

The most serious risk is field drift: if a mask or shift does not match the hardware register layout, the driver can preserve the wrong bits, overwrite adjacent fields, or fail to detect a status condition.

Other risks include:

- Using a `*_MASK` without applying the matching shift for multi-bit fields.
- Using a shift/mask pair with a similarly named register from another engine or IP version.
- Assuming full-width fields are safe for signed types; masks such as `0xffffffff` should be handled as unsigned 32-bit values.
- Misprogramming address fields that intentionally exclude low alignment bits.
- Clearing write-one-to-clear or sticky status bits accidentally during read-modify-write sequences.
- Treating generated field names as stable API beyond their matching hardware generation.

## Test/Build Signals

Build coverage catches malformed macros only when consumers reference them. Hardware behavior is the main validation.

Useful signals include:

- Successful compilation of AMDGPU code paths that include the OSS 2.4 register address, enum, and shift/mask headers together.
- Interrupt ring tests that validate `IH_RB_CNTL`, `IH_RB_RPTR`, `IH_RB_WPTR`, overflow, and writeback behavior.
- SDMA engine tests that validate ring pointer movement, indirect buffer execution, doorbells, preemption, context status, and performance counters on both engines.
- Reset and idle-poll tests that validate `SRBM_STATUS*`, `SRBM_SOFT_RESET`, and debug snapshot fields.
- HDP flush/coherency tests that validate host-visible memory updates and XDP busy/flush status.
- Static checks or generated-header comparison against the source register database to detect mask/shift drift.
