# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_e610.h

## Purpose

`ixgbe_e610.h` is the public local interface for the E610-specific ixgbe implementation. It declares the functions implemented by `ixgbe_e610.c` that other ixgbe source files may call for ACI commands, capabilities, PHY/link operations, NVM/EEPROM access, flash update support, reset, and firmware logging.

The header intentionally contains declarations rather than policy or data definitions. Its role is to let the broader driver call E610 firmware-backed operations without including the full implementation.

## Important APIs/Data Structures

- The header includes `ixgbe_type.h`, which supplies `struct ixgbe_hw`, ACI command payload structs, capability structs, link state, flash/NVM version structures, and enums used by every declaration.
- ACI command entry points include `ixgbe_aci_send_cmd()`, `ixgbe_aci_check_event_pending()`, `ixgbe_aci_get_event()`, and `ixgbe_fill_dflt_direct_cmd_desc()`.
- Capability and resource declarations include `ixgbe_acquire_res()`, `ixgbe_release_res()`, `ixgbe_aci_list_caps()`, `ixgbe_discover_dev_caps()`, `ixgbe_discover_func_caps()`, and `ixgbe_get_caps()`.
- PHY/link declarations cover firmware-backed PHY caps/config, link restart, link info, event masks, LED identify, media type, setup/check link, link capabilities, flow control, PHY power, low-power entry, and module identification.
- NVM/flash declarations cover NVM locking, read/update/erase, checksum validation, active/inactive version readers, flat NVM and Shadow RAM reads, EEPROM ops, write activation, EMPR, package data, component table passing, flash-data discovery, and PBA-facing operations implemented in the C file.
- Firmware logging declarations expose `ixgbe_fwlog_init()` and `ixgbe_fwlog_deinit()`.

## Control Flow

The header does not execute control flow, but it reveals the intended layering:

1. Low-level ACI helpers are used to submit firmware commands.
2. Resource/NVM lock helpers serialize shared firmware resources.
3. Capability and flash discovery functions populate `struct ixgbe_hw`.
4. PHY/link functions convert firmware state into ixgbe link state and apply requested configuration.
5. EEPROM/NVM functions expose firmware-controlled storage through the older ixgbe operation model.
6. Reset and firmware logging functions integrate E610 with generic driver lifecycle paths.

## Dependencies

- Direct dependency: `ixgbe_type.h`.
- Indirect dependencies are all types named in declarations: `struct libie_aq_desc`, `struct ixgbe_aci_event`, `enum libie_aq_res_id`, `enum libie_aq_res_access_type`, `enum ixgbe_aci_opc`, `struct ixgbe_hw_dev_caps`, `struct ixgbe_hw_func_caps`, `struct ixgbe_link_status`, NVM/OROM/netlist version structs, and E610 ACI payload structs.
- The header depends on include guards (`_IXGBE_E610_H_`) to avoid duplicate declarations across ixgbe compilation units.

## Integration Points

- `ixgbe_ethtool.c` uses E610 declarations such as `ixgbe_aci_set_port_id_led()` and flash-version refresh support.
- Common driver files can call declared reset, PHY, EEPROM, NVM, and firmware-log helpers through direct references or operation tables.
- `ixgbe_e610.c` must remain the single implementation source matching these declarations; signature drift would break compile-time integration.
- The header provides the bridge from E610-specific firmware mechanics to generic ixgbe abstractions in `struct ixgbe_hw` and its operation tables.

## Risks

- Because the header exposes many firmware-command helpers directly, unrelated ixgbe files can bypass higher-level operation tables and couple themselves to E610 details.
- The declarations depend on many types from `ixgbe_type.h`; changes to ACI struct names or enum layout can cause broad compile breakage.
- The public surface is large. Any function whose semantics change in `ixgbe_e610.c` requires auditing all callers that include this header.
- No inline validation exists here; argument validity, locking expectations, and ownership rules must be understood from the implementation.

## Test/Build Signals

- The primary signal is compile coverage: every declaration must match its definition and all caller expectations.
- Include-order health is indicated by successful compilation of files that include `ixgbe_e610.h` with only `ixgbe_type.h` as its explicit dependency.
- Runtime signals come from caller paths rather than this header directly: E610 probe, ethtool LED identify, link setup/check, EEPROM reads, flash version refresh, NVM updates, and firmware logging initialization.
