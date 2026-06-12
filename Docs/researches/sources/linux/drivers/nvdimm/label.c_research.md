# Research: sources/linux/drivers/nvdimm/label.c

## Purpose

This file implements namespace-label-area parsing, validation, slot allocation, index updates, active-label tracking, DPA reservation from labels, claim-class encoding, and persistent label updates for pmem namespaces.

## Important APIs/Data Structures

- Two namespace index blocks are validated and selected by `nd_label_validate()`, `__nd_label_validate()`, `best_seq()`, and `nd_label_next_nsindex()`.
- Active label slots are exposed through `nd_label_active_count()`, `nd_label_active()`, `nd_label_alloc_slot()`, `nd_label_free_slot()`, and `nd_label_nfree()`.
- `nd_label_data_init()` reads index and active label data from DIMM config space.
- `nd_label_reserve_dpa()` creates DPA resource reservations for valid active labels.
- `nsl_get_claim_class()` and `nsl_validate_type_guid()` interpret EFI/CXL abstraction fields as BTT/PFN/DAX/none classes.
- `nd_pmem_namespace_label_update()` writes or deletes labels for each mapping in a pmem region.

## Control Flow

- Label initialization starts by assuming 128-byte labels to read the largest possible indexes, then validates indexes using known label sizes and reads only active label slots.
- If valid index blocks exist, the current index is selected by sequence number and copied over the next index for staged updates.
- Slot allocation and freeing mutate the next index bitmap; `nd_label_write_index()` writes an updated index, advances current/next roles, and recalculates checksum.
- Pmem label updates allocate a free slot, populate UUID/name/position/cookie/DPA/rawsize/LBA/claim-class fields, write the label, reap old labels, then publish the new index.
- Namespace updates set `NSLABEL_FLAG_UPDATING` in the first pass and clear it in a second pass to satisfy UEFI expectations.

## Dependencies

- Uses label structure definitions from `label.h` and field accessors from `nd.h`.
- Uses DIMM config-data read/write functions and DPA allocation functions from `dimm_devs.c`.
- Uses region interleave cookie helpers, mapping label lists, and NVDIMM bus locking conventions.
- Uses `nd_fletcher64()` from `core.c` for checksum validation and calculation.

## Integration Points

- `dimm.c` calls label data initialization and DPA reservation during DIMM probe.
- `namespace_devs.c` consumes active label lists to create namespace devices and calls label update on sysfs namespace mutations.
- Claim class values written here drive `btt_devs.c`, PFN code, and `dax_devs.c` probe eligibility.
- CXL and EFI label formats are abstracted through the `nsl_*` accessors in `nd.h`.

## Risks

- Label updates are copy-on-write through alternating indexes; writing labels or indexes out of order can make the label area inconsistent after failure.
- The code must support 128-byte EFI, 256-byte EFI, and CXL label layouts with different fields and claim encodings.
- Slot bitmap manipulation assumes the bus lock; concurrent namespace sysfs updates could corrupt indexes without it.
- Rename handling marks old labels for reaping and renames DPA resource names; partial failure can leave stale resources or labels until the next successful update.
- Interleave-set cookies and type GUIDs must match across mappings or namespace discovery rejects labels.

## Test/Build Signals

- Validation tests should cover missing signatures, checksum failures, sequence comparisons, wrong label sizes, invalid slot numbers, and free bitmap edge cases.
- Update tests should verify create, resize, delete, rename, and two-phase clearing of `NSLABEL_FLAG_UPDATING`.
- Compatibility tests need EFI v1.1 labels, EFI v1.2 labels, and CXL labels.
- Runtime signals include DIMM `available_slots`, namespace discovery from labels, and DPA resources named `pmem-<uuid>`.
