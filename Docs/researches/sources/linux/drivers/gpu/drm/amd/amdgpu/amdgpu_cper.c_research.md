# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.c

## Purpose

This file generates AMDGPU CPER records for GPU RAS and ACA error reporting and stores them in a driver-managed ring buffer. It can produce fatal uncorrectable-error records, combined corrected/deferred runtime records, and a synthetic bad-page-threshold record. It also initializes and finalizes the CPER ring used to retain those records.

## Important APIs and Data Structures

- `amdgpu_cper_entry_fill_hdr()` initializes `struct cper_hdr` fields including signature, severity, timestamp, record ID, platform ID, creator ID, and notification GUID.
- `amdgpu_cper_entry_fill_fatal_section()`, `amdgpu_cper_entry_fill_runtime_section()`, and `amdgpu_cper_entry_fill_bad_page_threshold_section()` fill CPER section descriptors and payloads.
- `amdgpu_cper_alloc_entry()` allocates a CPER record sized for a CPER type and section count.
- `amdgpu_cper_generate_ue_record()`, `amdgpu_cper_generate_ce_records()`, and `amdgpu_cper_generate_bp_threshold_record()` are the high-level record generation APIs.
- `amdgpu_cper_ring_write()` writes serialized CPER records into an `amdgpu_ring` configured as `AMDGPU_RING_TYPE_CPER`.
- Internal helpers decode CPER headers in the ring so overwritten records can be skipped cleanly.

## Control Flow

Record generation allocates a zeroed CPER entry, fills the header, fills one or more sections from ACA bank register data or synthetic threshold data, writes the record bytes to `adev->cper.ring_buf`, and frees the temporary entry. Corrected and deferred errors are combined into one runtime CPER entry, with aggregate severity raised when any deferred error appears. Uncorrectable errors are emitted as one fatal record per bank.

The ring write path locks `adev->cper.ring_lock`, copies the source bytes in chunks that fit before wraparound or before the next CPER entry boundary, updates `wptr`, and advances `rptr` if the write overwrote unread entries. Ring initialization builds a no-scheduler software ring named `cper`; init enables CPER only for SR-IOV RAS CPER, UniRAS, or ACA-enabled devices.

## Dependencies

The file depends on AMD CPER layout definitions from `amd_cper.h`, ACA bank structures from `amdgpu_aca.h`, RAS manager state, AMDGPU ring helpers, SMUIO socket ID callbacks, PCI device IDs, kernel time conversion, GUID constants, and device logging.

## Integration Points

- RAS/ACA paths call the generation functions when hardware error data is available.
- The CPER state lives in `adev->cper` and is initialized/finalized during device setup/teardown.
- The generated ring can be consumed by diagnostic or platform-reporting paths that understand `AMDGPU_RING_TYPE_CPER`.

## Risks

- Allocation failure paths in generation functions must free partially allocated records; early returns after section-fill errors currently need close scrutiny for leaks.
- CPER record sizes and section offsets must stay consistent with the CPER structs and section count or consumers will parse corrupt entries.
- Ring overwrite logic depends on detecting `"CPER"` signatures and valid record lengths; corrupted or partial entries can confuse rptr adjustment.
- `count` is handled in bytes but ring positions are dwords; callers must provide dword-aligned record sizes.
- Feature gating differs between init and fini conditions, so teardown changes should preserve the same enablement model.
- The snapshot shows a duplicated declaration in `amdgpu_cper_alloc_entry()`, which is a build signal to verify against source provenance.

## Test and Build Signals

- Build requires CPER, ACA, RAS, and AMDGPU ring definitions to remain in sync.
- Unit-like validation can generate UE, CE/DE, and bad-page-threshold records and verify CPER signatures, record lengths, section counts, severities, GUIDs, and wraparound behavior.
- Runtime signals include CPER ring initialization logs, absence of allocation leaks under injected errors, and correct behavior when CPER support is disabled.
