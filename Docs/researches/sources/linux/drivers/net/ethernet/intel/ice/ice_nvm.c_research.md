# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_nvm.c

## Purpose

`ice_nvm.c` implements low-level NVM, flash-bank, Shadow RAM, Option ROM, and netlist access for the Intel ice driver. It wraps firmware AdminQ NVM opcodes for read, write, erase, checksum, write-activate, EMPR, and PLDM-like package/component update flows, and it initializes cached flash metadata used by later version queries and update code.

## Important APIs/Data Structures

- `ice_aq_read_nvm()`, `ice_aq_update_nvm()`, and `ice_aq_erase_nvm()` build `libie_aq_desc` descriptors around `struct ice_aqc_nvm` and submit AdminQ NVM opcodes.
- `ice_read_flat_nvm()` exposes byte-oriented NVM reads, splitting work into AdminQ-sized pages and Shadow RAM sector boundaries.
- `ice_acquire_nvm()` and `ice_release_nvm()` serialize NVM ownership through the firmware resource API, except in blank NVM mode.
- `ice_get_pfa_module_tlv()` walks Shadow RAM Preserved Field Area TLVs and returns TLV offsets/lengths.
- `ice_read_pba_string()` extracts the PBA number as big-endian word pairs from the PFA PBA block.
- `ice_get_inactive_nvm_ver()`, `ice_get_inactive_orom_ver()`, and `ice_get_inactive_netlist_ver()` read pending-update metadata from inactive banks.
- `ice_init_nvm()` discovers Shadow RAM size, flash size, active banks, CSS header lengths, and active NVM/OROM/netlist versions.
- `struct ice_bank_info` and `struct ice_flash_info` are updated through `hw->flash` fields; `struct ice_orom_civd_info` is used to validate OROM combo version data.

## Control Flow

NVM read paths start by acquiring the NVM resource, then call `ice_read_flat_nvm()` or a typed helper. `ice_read_flat_nvm()` validates Shadow RAM bounds, repeatedly computes a safe read size up to `ICE_AQ_MAX_BUF_LEN`, marks the last AdminQ command, and returns the actual byte count through `length`.

Initialization starts in `ice_init_nvm()`. It reads device registers for Shadow RAM size and blank-mode state, rejects unsupported blank mode, discovers flash size by bisection over flat NVM reads, determines active NVM/OROM/netlist banks from the Shadow RAM control word, reads bank pointers/sizes, discovers active and inactive CSS header lengths, then fills active NVM, OROM, and netlist version structures.

Flash-bank addressing is centralized in `ice_get_flash_bank_offset()`. It selects a module pointer/size and active-bank enum, then offsets into either the active or inactive half of that module. `ice_read_flash_module()` uses that offset and performs a flat flash read under NVM ownership.

Version readers compose these helpers. NVM version reads the Shadow RAM copy inside the NVM bank after the CSS header. OROM version reads the whole OROM bank into a vmalloc buffer, scans 512-byte aligned CIVD records, validates the `$CIV` signature and byte-sum checksum, then decodes combo version fields. Netlist version validates module ID and size, reads an ID block, converts little-endian words, and assembles version/hash fields.

## Dependencies

- Includes `linux/vmalloc.h` and `ice_common.h`.
- Uses Linux helpers such as `FIELD_GET`, `BIT`, `check_add_overflow`, `roundup`, `vzalloc`, `vfree`, `kcalloc`, `kfree`, and endian conversion helpers.
- Relies on AdminQ descriptor helpers: `ice_fill_dflt_direct_cmd_desc()`, `ice_aq_send_cmd()`, and `libie_aq_raw()`.
- Relies on resource helpers `ice_acquire_res()` and `ice_release_res()`.
- Uses register access through `rd32()` and NVM/flash constants from included driver headers.

## Integration Points

- Device startup calls `ice_init_nvm()` to populate `hw->flash`; later flash-bank helpers assume this cache has valid bank pointers, sizes, CSS header lengths, and version fields.
- Firmware update and diagnostics use inactive-bank version functions to report pending update metadata before activation.
- Update flows use `ice_nvm_set_pkg_data()`, `ice_nvm_pass_component_tbl()`, `ice_aq_update_nvm()`, `ice_aq_erase_nvm()`, `ice_nvm_write_activate()`, and `ice_aq_nvm_update_empr()`.
- User-visible identifiers such as PBA strings are read through the PFA TLV path.

## Risks

- Many helpers assume `hw->flash.banks` was initialized; calling inactive-bank readers before `ice_init_nvm()` can compute invalid offsets.
- `ice_read_flat_nvm()` can partially fill a caller buffer before returning an error, so callers must not treat failed reads as all-or-nothing.
- Packed flash records and raw casts require correct firmware layout and alignment expectations.
- PFA TLV walking can fail on malformed lengths; overflow checks are present for 16-bit pointer arithmetic but malformed content still produces hard errors.
- OROM CIVD scanning allocates the full OROM bank and can fail under memory pressure.
- Firmware AdminQ behavior determines many error paths; `ice_discover_flash_size()` only treats one specific EINVAL response as an upper-bound signal.

## Test/Build Signals

- Compile coverage should catch descriptor type, endian, and constant mismatches because the file heavily uses driver structs/macros.
- Runtime validation needs hardware or firmware-backed tests that exercise NVM reads, inactive-bank metadata, checksum validation, and update commands.
- Useful negative tests include invalid offsets, Shadow RAM out-of-bounds reads, malformed PFA TLVs, invalid CIVD checksum, blank NVM mode, and missing netlist ID blocks.
- Debug output is gated through `ice_debug()` with `ICE_DBG_NVM` and `ICE_DBG_INIT`, so dynamic-debug or debug-mask runs are important for diagnosing failures.
