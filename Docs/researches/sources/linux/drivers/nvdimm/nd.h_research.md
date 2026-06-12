# Research: sources/linux/drivers/nvdimm/nd.h

## Purpose

This private shared header defines the core libnvdimm runtime structures, namespace label accessors, region/mapping objects, BTT/PFN/DAX personality objects, async modes, constants, and cross-subsystem prototypes used across the selected NVDIMM files.

## Important APIs/Data Structures

- `struct nvdimm_drvdata` caches DIMM label-area state, config-data buffer, CXL flag, active/next namespace indexes, DPA resource root, and kref.
- The `nsl_*` inline accessors abstract EFI vs CXL namespace label fields for name, slot, checksum, flags, DPA, raw size, UUID, position, range count, LBA size, and interleave cookie.
- `struct nd_mapping` ties a DIMM to a region slice, active label list, lock, and enabled `nvdimm_drvdata`.
- `struct nd_region` is the parent of namespaces and personality devices, with seed devices, mapping array, badblocks, interleave set, lanes, and flush callback.
- `struct nd_btt`, `struct nd_pfn`, and `struct nd_dax` describe namespace personalities.
- Prototypes expose bus/device registration, label operations, namespace capacity/probe, BTT/PFN/DAX probe/create, badblock helpers, and namespace enable/disable.

## Control Flow

- Label parsing and namespace creation use `nsl_*` accessors so the same control flow works for EFI and CXL labels.
- Region activation populates `nd_mapping` entries with `nvdimm_drvdata`, active labels, and namespace/personality seed devices.
- Personality devices attach to `nd_namespace_common` objects through fields in `nd_btt`, `nd_pfn`, and embedded `nd_dax.nd_pfn`.
- The async device API and `DEFINE_GUARD(nvdimm_bus, ...)` support consistent registration and bus-lock usage across the implementation.

## Dependencies

- Includes public libnvdimm, badblocks, block device, device, mutex, ndctl, type headers, and local `label.h`.
- References structures and functions implemented across bus, core, dimm, label, namespace, BTT, PFN, DAX, and region files.

## Integration Points

- Every listed NVDIMM C file includes this header directly or indirectly for shared type definitions and prototypes.
- `label.c` is the heaviest user of label accessors and sequence helpers.
- `namespace_devs.c` depends on region, mapping, and personality structs for discovery/provisioning.
- `btt.c`, `btt_devs.c`, and `dax_devs.c` consume personality declarations and conditional stubs.

## Risks

- EFI/CXL accessor behavior differs intentionally; direct field access bypasses compatibility checks and can corrupt labels.
- `nd_mapping.ndd` has special lifetime rules: most users must call `to_ndd()` under the bus lock instead of using the cached pointer directly.
- Conditional stubs for BTT/PFN/DAX/claim support must match real behavior closely enough for feature-disabled builds.
- The region structure contains flexible mappings and per-CPU lanes; allocation and initialization must match `ndr_mappings`.

## Test/Build Signals

- Build matrix should cover BTT, PFN, DAX, and ND_CLAIM enabled/disabled to validate real prototypes and inline stubs.
- Label tests should confirm `nsl_*` accessors round-trip both EFI and CXL fields.
- Region and namespace tests should validate seed-device creation, lane acquisition users, badblock checks, and personality probe routing.
