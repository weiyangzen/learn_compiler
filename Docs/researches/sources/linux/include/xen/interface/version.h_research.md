# Research: sources/linux/include/xen/interface/version.h

## Purpose
`version.h` defines the Xen version hypercall ABI for discovering hypervisor version, build metadata, capabilities, platform parameters, feature bitmaps, page size, guest handle, command line, and build id.

## Important APIs/data structures
- `XENVER_version` returns packed major/minor version.
- `xen_extraversion`, `xen_compile_info`, `xen_capabilities_info`, `xen_changeset_info`, and `xen_commandline` carry fixed-size strings.
- `xen_platform_parameters` reports `virt_start`.
- `xen_feature_info` returns feature submaps and includes `features.h`.
- `xen_build_id` uses a length plus flexible byte buffer.

## Control flow
Callers invoke `HYPERVISOR_xen_version` with a `XENVER_*` command and an optional command-specific buffer. Most commands return zero on success; `XENVER_version` directly returns the packed version, and `XENVER_build_id` can be queried with an empty buffer to discover required size.

## Dependencies
The header depends on Xen base types and `xen/interface/features.h` for feature bits. Consumers must provide buffers with the exact ABI sizes declared here.

## Integration points
Linux uses these definitions during Xen feature discovery, compatibility checks, PV address-space setup, diagnostics, and display of hypervisor build identity.

## Risks
Fixed-size string buffers may be truncated by design. Feature submap indexes must be interpreted against the matching `features.h` definitions. Version checks should prefer feature detection when behavior can vary across backports.

## Test/build signals
Build coverage comes from Xen initialization and feature code. Runtime signals include reported Xen version strings, valid capabilities text, expected page size, and successful feature bitmap queries.
