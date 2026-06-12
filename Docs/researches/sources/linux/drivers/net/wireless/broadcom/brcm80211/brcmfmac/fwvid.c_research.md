# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.c

## Purpose

`fwvid.c` selects and manages firmware-vendor-specific operations for brcmfmac. It maps a bus-reported firmware vendor ID to a vendor operations table, supports static built-in vendors and module-loaded vendor providers, tracks driver instances attached to each vendor, and cleans up instances when a vendor module unloads.

## Important APIs/Data Structures

- `struct brcmf_fwvid_entry` stores the vendor name, `brcmf_fwvid_ops` pointer, attached driver list, and, for modular builds, the vendor module and registration completion.
- `fwvid_list` contains entries for WCC, CYW, and BCA firmware vendors.
- `brcmf_fwvid_register_vendor` and `brcmf_fwvid_unregister_vendor` are exported for vendor modules when brcmfmac is built as a module.
- `brcmf_fwvid_attach` validates `drvr->bus_if->fwvid`, requests the vendor module if needed, installs `drvr->vops`, and adds the bus instance to the vendor's driver list.
- `brcmf_fwvid_detach` clears `drvr->vops` and removes the bus instance from the list.
- `brcmf_fwvid_vendor_name` returns the selected vendor label.

## Control Flow

In built-in builds, `FWVID_ENTRY_INIT` initializes each entry with a compile-time vops pointer from included vendor headers. In modular brcmfmac builds, entries start without vops and `brcmf_fwvid_attach` calls `request_module("brcmfmac-%s", name)` under controlled lock release, then waits for the vendor module to register and complete `reg_done`.

Vendor registration validates the vendor ID and required vops fields, stores the module and operations under `fwvid_list_lock`, and completes waiters. Unregistration removes all attached buses for that vendor by calling `brcmf_bus_remove`, then clears vops and reinitializes the completion.

## Dependencies

This file depends on Linux module loading, completions, mutexes, lists, jiffies/workqueue-related headers, and exported-symbol support. Internal dependencies include `core.h`, `bus.h`, `debug.h`, `fwvid.h`, and vendor vops headers under `wcc/`, `cyw/`, and `bca/`.

## Integration Points

The bus layer sets `drvr->bus_if->fwvid`; core attach calls `brcmf_fwvid_attach` so later feature, event, cfg80211, SAE, and firmware-event allocation paths can use `drvr->vops`. Vendor modules call the exported register/unregister functions. Unregister integrates with bus teardown by removing devices attached to the outgoing vendor module.

## Risks

The modular path has a subtle lock handoff: `brcmf_fwvid_request_module` unlocks while requesting and waiting, then relocks only on success. Callers must not return on failure while still assuming the mutex is held. Vendor ID validation is essential because `fwvid_list` indexing is direct. Unregister removes active bus instances, so ordering with in-flight driver operations must remain safe. `brcmf_fwvid_vendor_name` indexes without local range checking and relies on earlier validation.

## Test/Build Signals

Build signals differ between built-in and modular configurations. Built-in builds must resolve `WCC_VOPS`, `CYW_VOPS`, and `BCA_VOPS`; modular builds must export and consume registration symbols. Runtime signals include successful vendor attach, non-null `drvr->vops`, correct module autoload names such as `brcmfmac-cyw`, and clean bus removal on vendor module unload.
