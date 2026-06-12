# Research: sources/linux/drivers/nfc/st-nci/st-nci.h

## Purpose

This header defines shared ST-NCI private constants, secure-element state, vendor command IDs, and exported interfaces used across the ST-NCI core, NDLC, transports, secure-element, and vendor-command files.

## Important APIs/Data Structures

- Runtime flags include `ST_NCI_RUNNING` and `ST_NCI_FACTORY_MODE`.
- Proprietary command constants include `ST_NCI_CORE_PROP`, `ST_NCI_SET_NFC_MODE`, `ST_NCI_DEVICE_MGNT_GATE`, and ST vendor OUI.
- `struct st_nci_se_status` records UICC/eSE presence from firmware properties.
- `struct st_nci_se_info` stores ATR, callbacks, timers, wait-time state, activation state, and secure-element presence pointer.
- `struct st_nci_info` stores the NDLC pointer and flags.
- Function declarations expose core probe/remove, secure-element callbacks, HCI event/cmd handlers, and vendor-command registration.

## Control Flow

The header has no runtime flow. It defines the shared contracts used by `core.c` to install NCI ops, by `se.c` to manage HCI/SE behavior, by `vendor_cmds.c` to register subcommands, and by NDLC/transports to register the core.

## Dependencies

It depends on Linux NFC/NCI/HCI types, timers, completions, sk_buffs, and the NDLC forward declaration.

## Integration Points

All local ST-NCI implementation files include this header. Bus transports fill `struct st_nci_se_status`, NDLC calls `st_nci_probe`, and the NCI core callbacks fan out to functions declared here.

## Risks

Vendor command enum values are ABI-facing through NFC vendor commands, so changing them breaks userspace. Secure-element state combines timer callbacks and normal command callbacks in one structure; field lifetime and initialization must stay aligned with `st_nci_se_init/deinit`. Flag bit positions must not collide.

## Test/Build Signals

Build signals include consistent declarations across all ST-NCI objects. Runtime signals include vendor command IDs matching userspace expectations, secure-element timers initialized before use, and NCI ops calling the declared functions successfully.
