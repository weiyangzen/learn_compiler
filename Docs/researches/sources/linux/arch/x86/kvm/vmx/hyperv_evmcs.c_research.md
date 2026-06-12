# Research: sources/linux/arch/x86/kvm/vmx/hyperv_evmcs.c

## Purpose
This file contains the eVMCS field mapping table shared by "Hyper-V on KVM" and "KVM on Hyper-V" scenarios. It translates VMCS field encodings into offsets within `struct hv_enlightened_vmcs` and associates each field with the Hyper-V clean-field group that should be invalidated when the field changes.

## Important APIs/Data Structures
- `struct evmcs_field vmcs_field_to_evmcs_1[]`: the core lookup table indexed by `ENC_TO_VMCS12_IDX(field)` for eVMCS version 1.
- `const unsigned int nr_evmcs_1_fields`: table size exported for bounds checking.
- Macros:
  - `EVMCS1_OFFSET(x)`: computes the struct offset of an eVMCS field.
  - `EVMCS1_FIELD(number, name, clean_field)`: populates one lookup-table entry using a VMCS encoding, target member name, and clean-field identifier.
- The table spans 64-bit RW/RO fields, 32-bit RW/RO fields, and 16-bit RW fields, including guest state, host state, control state, exit state, and translation-related fields.

## Control Flow
There are no functions in this file beyond static initialization support; the effective control flow is table-driven:
- At compile time, the array is populated so consumers can later do O(1)-style field-encoding lookups.
- Fields omitted from eVMCS or unsupported by KVM are intentionally left without populated entries, creating "holes" that lookup helpers can treat as absent.
- Comments document categories of unsupported or unused fields, including future-looking CET/LBR-related items and fields Hyper-V does not currently support.

## Dependencies
- Includes `"hyperv_evmcs.h"`, which provides `struct evmcs_field`, `ENC_TO_VMCS12_IDX`, VMCS encoding constants, Hyper-V clean-field enums, and the `struct hv_enlightened_vmcs` definition via Hyper-V headers.
- Uses `offsetof(...)` and array sizing macros made available through the included headers.
- Depends on the exact layout of `struct hv_enlightened_vmcs`; the stored offsets are only correct if that external structure definition remains aligned with the Hyper-V ABI.

## Integration Points
- Consumed by eVMCS lookup code in `hyperv_evmcs.h`, particularly `evmcs_field_offset(...)`, which uses the table to convert generic VMCS field accesses into enlightened-VMCS offsets.
- Enables shared code paths that can operate on `struct hv_enlightened_vmcs` using VMCS field encodings instead of hardcoding member accesses.
- The clean-field tags integrate with Hyper-V's optimization model for tracking which groups of state are "dirty" versus already synchronized.

## Risks
- The array is effectively an ABI map; wrong offsets or wrong clean-field tags can corrupt nested VMCS state synchronization in ways that are hard to diagnose.
- Unsupported fields are represented by holes, so callers must use the helper API correctly and not assume every encoding maps to a valid offset.
- The file mixes KVM-supported, Hyper-V-unsupported, and KVM-unused cases; future feature additions need careful auditing to avoid exposing partially implemented fields.
- Because this table is shared across two virtualization arrangements, regressions can affect both KVM-as-host and KVM-as-nested-guest scenarios.

## Test/Build Signals
- Build signal: successful compilation proves the referenced `struct hv_enlightened_vmcs` members still exist and the table remains structurally valid.
- Runtime signal: nested Hyper-V guests using eVMCS should be able to read/write mapped VMCS fields correctly and observe appropriate clean-field invalidation behavior.
- There are no self-tests in this file; correctness is inferred from eVMCS field access behavior during nested virtualization.
