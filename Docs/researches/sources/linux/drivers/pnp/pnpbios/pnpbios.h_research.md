# Research: sources/linux/drivers/pnp/pnpbios/pnpbios.h

## Purpose
This private header defines PNPBIOS constants, packed firmware data structures, BIOS-call prototypes, parser interfaces, and optional procfs stubs.

## Important APIs/data structures
- Return/status constants cover PNP and ESCD BIOS service results.
- Event/message constants describe docking and configuration messages.
- PNPBIOS device flags include no-disable, no-config, bootable, dock, removable, and static/dynamic helpers.
- Packed structures include `pnp_dev_node_info`, `pnp_docking_station_info`, `pnp_isa_config_struc`, `escd_info_struc`, `pnp_bios_node`, and `union pnp_bios_install_struct`.
- Prototypes cover low-level BIOS calls, resource parser/encoder functions, procfs functions, and global state such as `node_info` and `pnpbios_dont_use_current_config`.

## Control flow
There is no direct executable flow except inline procfs stubs when `CONFIG_PNPBIOS_PROC_FS` is disabled. Macros such as `pnpbios_is_static()` and `pnpbios_is_dynamic()` are used by core logic to choose capabilities and allowed operations.

## Dependencies
The header assumes PNPBIOS is built only in the legacy x86 environment where these BIOS structures and selectors make sense. It depends on PNP device structures from the including files.

## Integration points
`core.c`, `bioscalls.c`, `proc.c`, and `rsparser.c` all include this header to share the firmware ABI contract. Optional procfs integration is hidden behind inline stubs for non-proc builds.

## Risks
The structures are packed to match firmware ABI; changing fields or alignment would break BIOS calls. Flag helper semantics drive whether current/dynamic configuration can be read or written, so mistakes can expose unsafe operations.

## Test/build signals
PNPBIOS builds should compile all backend files against this header. Builds without `CONFIG_PNPBIOS_PROC_FS` should use inline no-op procfs stubs without unresolved symbols.
