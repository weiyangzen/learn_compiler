# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_nvm.h

## Purpose

`ice_nvm.h` declares the public NVM and flash-management interface used by the ice driver. It exposes AdminQ NVM command wrappers, Shadow RAM readers, active/inactive version readers, initialization, checksum validation, activation, and package/component update helpers.

## Important APIs/Data Structures

- `struct ice_orom_civd_info` models the packed Option ROM CIVD record, including `$CIV` signature, checksum, combo version, and UTF-16-like combo name.
- `ice_acquire_nvm()` and `ice_release_nvm()` manage firmware NVM resource ownership.
- `ice_aq_read_nvm()`, `ice_aq_update_nvm()`, `ice_aq_erase_nvm()`, `ice_nvm_write_activate()`, and `ice_aq_nvm_update_empr()` expose AdminQ NVM control.
- `ice_read_flat_nvm()` and `ice_read_sr_word()` expose raw byte and Shadow RAM word reads.
- `ice_get_pfa_module_tlv()` and `ice_read_pba_string()` expose PFA/PBA helpers.
- `ice_get_inactive_orom_ver()`, `ice_get_inactive_nvm_ver()`, and `ice_get_inactive_netlist_ver()` expose pending-bank version queries.
- `ice_nvm_set_pkg_data()` and `ice_nvm_pass_component_tbl()` expose package update staging commands.

## Control Flow

This header has no executable control flow. It defines the contract that implementation and callers follow: callers acquire or indirectly use NVM access helpers, issue reads/writes/erase/activation commands, and query version or PFA data through typed helpers.

## Dependencies

- Uses driver types declared elsewhere, including `struct ice_hw`, `struct ice_sq_cd`, `struct ice_orom_info`, `struct ice_nvm_info`, `struct ice_netlist_info`, and `enum ice_aq_res_access_type`.
- Uses fixed-width and endian-annotated kernel types such as `u8`, `u16`, `u32`, `bool`, `__le16`, and `__le32`.
- Depends on packed-structure support through `__packed`.

## Integration Points

- Included by code that needs to initialize `hw->flash`, inspect NVM state, read identity strings, or drive firmware update operations.
- The inactive-version APIs provide integration with update/reporting paths that need to inspect not-yet-activated images.
- AdminQ update helpers integrate with firmware update flows and must match firmware command descriptor layout.

## Risks

- The header exposes low-level operations with hardware side effects; incorrect command flags or offsets can affect firmware flash state.
- `struct ice_orom_civd_info` is layout-sensitive and must remain packed and consistent with firmware.
- The API relies on callers passing correctly sized buffers and correctly interpreting partial-read behavior from `ice_read_flat_nvm()`.

## Test/Build Signals

- Build coverage should verify all declared types are visible through include ordering.
- ABI/layout-sensitive checks should cover `struct ice_orom_civd_info` size and packing where possible.
- Integration tests should compile update, ethtool/diagnostic, and initialization paths that include this header.
