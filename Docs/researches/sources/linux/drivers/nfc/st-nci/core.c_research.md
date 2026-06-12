# Research: sources/linux/drivers/nfc/st-nci/core.c

## Purpose

This file implements the shared NCI core for STMicroelectronics ST-NCI controllers. It registers the NCI device, bridges NCI send/open/close operations onto the NDLC transport, maps a proprietary ISO15693 RF protocol, and installs secure-element and vendor-command hooks.

## Important APIs/Data Structures

- `st_nci_ops` is the NCI operations table with init, open, close, send, RF protocol mapping, secure-element callbacks, HCI callbacks, and proprietary response ops.
- `struct st_nci_info` stores the NDLC transport pointer and runtime flags.
- `st_nci_probe` and `st_nci_remove` are exported to the NDLC layer.
- `st_nci_prop_ops` handles proprietary `ST_NCI_CORE_PROP` responses.

## Control Flow

NDLC probe calls `st_nci_probe`, which allocates state, declares supported protocols, allocates an NCI device with transport head/tailroom, stores driver data, registers vendor commands, registers the NCI device, and initializes secure-element timers/status. NCI open sets `ST_NCI_RUNNING` and powers the NDLC transport. NCI init sends a proprietary NFC-mode-on command. NCI send checks the running flag and queues the skb through `ndlc_send`. Close sends the NDLC close sequence and clears the running flag. Remove closes the transport and unregisters/frees the NCI device.

## Dependencies

The file depends on the NFC NCI core, NDLC transport declarations, ST-NCI private header definitions, secure-element support from `se.c`, and vendor command registration from `vendor_cmds.c`.

## Integration Points

Bus transports call `ndlc_probe`, which in turn calls `st_nci_probe`. The NCI core calls `st_nci_ops`. Secure-element integration is exposed through NCI callbacks such as `discover_se`, `enable_se`, and `se_io`; HCI-over-NCI events are dispatched to `se.c`.

## Risks

The running flag controls send acceptance; failing to clear it after open errors would leave inconsistent state. `st_nci_send` returns `-EBUSY` without freeing the skb when not running, so ownership must match NCI core expectations. Probe error handling frees the NCI device but depends on vendor command registration happening before device registration.

## Test/Build Signals

Build signals include exported `st_nci_probe/remove` resolving from NDLC and secure-element/vendor symbols resolving into the shared object. Runtime signals include NCI device registration, successful proprietary mode-set command, NDLC open/close on NCI open/close, and vendor command registration.
