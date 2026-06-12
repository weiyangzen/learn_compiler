# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/coex.h

## Purpose
This header exposes the MLD Bluetooth coexistence initialization and notification handling APIs.

## Important APIs/data structures
It declares `iwl_mld_send_bt_init_conf()` and `iwl_mld_handle_bt_coex_notif()`. It includes `mld.h` for driver state and uses `struct iwl_rx_packet` through included dependencies.

## Control flow
The header has no executable flow. It defines the interface between firmware setup/notification dispatch and the coexistence implementation.

## Dependencies
It depends on MLD core types and firmware RX packet visibility from included headers.

## Integration points
Callers use this header to send initial BT coexistence configuration and route BT coexistence notifications to `coex.c`.

## Risks
Small headers like this can hide missing direct includes in call sites if `mld.h` changes. The API is intentionally narrow, so any future coexistence policy expansion may require signature changes.

## Test/build signals
Build signals are successful compilation of coexistence call sites. Runtime signals are handled in `coex.c`: BT config command success and notification-driven activity updates.
