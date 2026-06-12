# Research: sources/linux/include/linux/kho/abi/kexec_metadata.h

## Purpose
This header defines a small optional KHO metadata payload that records which kernel initiated kexec and how many kexec boots have occurred since cold boot.

## Important APIs/Data Structures
`KHO_KEXEC_METADATA_VERSION` is the structure version. `struct kho_kexec_metadata` contains `version`, `previous_release`, and `kexec_count` in a packed layout. `KHO_METADATA_NODE_NAME` names the KHO subtree.

## Control Flow
The old kernel serializes this struct into preserved memory and registers it under the `kexec-metadata` KHO subtree. The new kernel reads `version` first, then interprets release and count fields.

## Dependencies
It depends on Linux fixed-width types and `linux/utsname.h` for `__NEW_UTS_LEN`, which constrains the release string field.

## Integration Points
The metadata subtree integrates with `kho_add_subtree()` users without changing the core KHO ABI. Boot or diagnostics code can use it to identify kexec lineage.

## Risks
Because the format is a plain packed C struct, field order and size are ABI-sensitive. `version` must remain first for future compatibility checks.

## Test/Build Signals
Tests should check packed size, null-terminated release handling, version mismatch behavior, and count increment across repeated kexec handovers.
