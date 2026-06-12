# Research: sources/linux/include/linux/vdso_datastore.h

## Purpose
Declares vDSO datastore setup and VVAR mapping helpers. It connects architecture vDSO data pages with mm special mappings used by userspace fast paths.

## Important APIs/Data Structures
Exports `vdso_vvar_mapping`, `vdso_install_vvar_mapping`, and `vdso_setup_data_pages` when the VDSO datastore is enabled. The disabled path provides an empty setup inline.

## Control Flow
Boot or architecture initialization calls `vdso_setup_data_pages`. During exec or mm setup, `vdso_install_vvar_mapping` installs the special VVAR mapping at a requested address using `vdso_vvar_mapping`.

## Dependencies
Includes `linux/mm_types.h` and depends on `vm_special_mapping`, `mm_struct`, and architecture vDSO code for implementation.

## Integration Points
Used by architecture-specific vDSO setup and process memory layout code to expose read-only kernel-maintained time or system data to userspace.

## Risks
Mapping addresses and permissions must be correct because VVAR pages are visible to userspace. Disabled setup must still leave architectures that do not use this datastore compiling cleanly. Data-page initialization ordering matters for early userspace.

## Test/Build Signals
Build signals are architectures with and without VDSO datastore support. Runtime validation includes process VVAR mapping presence, vDSO time calls, permissions checks, and boot-time setup ordering.
