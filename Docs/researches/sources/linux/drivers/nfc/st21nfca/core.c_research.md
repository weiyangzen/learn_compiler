# Research: sources/linux/drivers/nfc/st21nfca/core.c

## Purpose

This file implements the shared HCI core for ST21NFCA NFC controllers. It registers an NFC HCI device, manages HCI sessions and gates, configures polling/card-emulation modes, translates discovered HCI gates into NFC targets, routes events, and exposes secure-element, DEP, and vendor-command hooks.

## Important APIs/Data Structures

- `st21nfca_hci_ops` is the NFC HCI operations table used by the NFC HCI core.
- `st21nfca_gates` declares built-in reader, card, loopback, management, and secure-element gates.
- `struct st21nfca_hci_info` stores PHY callbacks, HCI device pointer, state, async callback state, DEP state, SE state, vendor state, and locking.
- `st21nfca_hci_probe` and `st21nfca_hci_remove` are exported for the physical layer.
- Helper functions read ISO14443/ISO15693 target data and complete target discovery.

## Control Flow

The I2C PHY calls `st21nfca_hci_probe`, which allocates private state, initializes HCI gate data and a per-device session ID, allocates/registers an NFC HCI device, then initializes DEP, SE, and vendor-command support. Open powers the PHY and moves state from cold to ready; close disables the PHY. Ready-time setup programs secure-element whitelist, enables NFC mode, ends stale reader operation, and logs software version. Poll start configures reader gates according to requested initiator protocols and configures card-F parameters for NFC-DEP target mode. Discovered targets are populated by reading HCI parameters from the active gate. Events are routed by gate to admin, card-F DEP, connectivity, APDU reader, or loopback handlers. Remove deinitializes DEP/SE, unregisters/frees HCI device, and frees private state.

## Dependencies

The file depends on the NFC HCI core, NFC target/protocol helpers, local DEP/SE/vendor modules, and PHY callbacks supplied by the I2C layer.

## Integration Points

The I2C transport supplies `nfc_phy_ops` and LLC information. The NFC HCI core invokes `st21nfca_hci_ops`. `dep.c`, `se.c`, and `vendor_cmds.c` plug into event routing and operation callbacks declared here.

## Risks

HCI gate and pipe reconstruction is device-specific and depends on dynamic pipe metadata; incorrect mapping can route events to the wrong subsystem. Poll configuration changes multiple gates and parameters, so partial failures can leave the controller in a mixed state. Device numbering uses a bitmap for session IDs but removal does not visibly clear the bit in this file, which can matter across repeated probe/remove cycles.

## Test/Build Signals

Build signals include successful linkage with DEP, SE, vendor, and transport exports. Runtime signals include HCI device registration, successful session load, NFC mode enable, protocol polling, target discovery for Type A/F/ISO15693, NFC-DEP link up/down, and correct event dispatch to SE/DEP/vendor paths.
