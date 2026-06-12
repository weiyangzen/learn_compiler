# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.h

## Purpose

This header defines the AMDGPU CPER interface and state container. It gives RAS/ACA code a compact API for allocating, filling, generating, and ring-buffering CPER records without exposing the implementation details of the record writer.

## Important APIs and Data Structures

- `enum amdgpu_cper_type` identifies runtime, fatal, boot, and bad-page-threshold CPER record layouts.
- `struct amdgpu_cper` stores enablement state, unique record IDs, locks, lifetime counts, the software CPER ring, and ring write pointer metadata.
- Size and offset macros such as `HDR_LEN`, `SEC_DESC_LEN`, `SEC_DESC_OFFSET()`, `FATAL_SEC_OFFSET()`, and `NONSTD_SEC_OFFSET()` define the serialized CPER layout.
- Public functions fill headers/sections, allocate entries, generate records from ACA bank data, write records into the ring, and initialize/finalize CPER support.

## Control Flow

The header has no executable logic, but it encodes the layout contract used by `amdgpu_cper.c`. Callers allocate or generate entries using the declared APIs; generated records eventually flow through `amdgpu_cper_ring_write()` into `adev->cper.ring_buf`.

## Dependencies

The header includes `amd_cper.h` for CPER struct definitions and `amdgpu_aca.h` for ACA bank inputs. It also relies on AMDGPU device and ring types being visible through normal driver include order.

## Integration Points

- Embedded in `struct amdgpu_device` as `adev->cper`.
- Used by ACA/RAS code to emit platform-consumable error records.
- Uses the AMDGPU ring abstraction even though the CPER ring is a software diagnostic buffer with no scheduler.

## Risks

- Offset macros are layout-critical; changing a CPER struct can silently break serialized records if these macros are not kept synchronized.
- `CPER_MAX_ALLOWED_COUNT` and `CPER_MAX_RING_SIZE` bound memory and record retention; increasing them changes memory footprint.
- Section count is a `uint16_t`, while the fixed pointer array is bounded by `CPER_MAX_ALLOWED_COUNT`; callers must not exceed expected counts.

## Test and Build Signals

- Compile errors indicate drift between CPER struct definitions, ACA definitions, and the fill/generate prototypes.
- Binary-layout tests should verify offsets and sizes for each record type.
- Runtime validation should cover disabled CPER paths, SR-IOV VF CPER enablement, ACA enablement, and ring wraparound.
