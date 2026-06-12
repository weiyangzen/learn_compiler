# Research: sources/linux/drivers/watchdog/ibmasr.c

## Purpose
This file implements the IBM Automatic Server Restart watchdog for several IBM xSeries machine types. It discovers the ASR hardware from DMI strings and exposes a legacy `/dev/watchdog` miscdevice.

## Important APIs/data structures
ASR type constants describe Topaz, Jasper, Pearl, Juniper, and Spruce hardware. Global state stores type, base/length, read/write addresses, toggle/disable masks, open state, magic-close flag, and spinlock. `struct ibmasr_id` maps DMI descriptions to ASR types.

## Control flow
Module init scans DMI devices for known ASR descriptions, calculates and reserves the hardware I/O region, then registers the miscdevice. Address discovery is type-specific: Topaz and Jasper query Super I/O/PCI-related registers, while Pearl/Juniper/Spruce use fixed addresses. Open enforces single-open, toggles, and enables ASR. Write scans for magic close and toggles the watchdog. Ioctl supports support/status, set options, keepalive, and fixed get-timeout of 256 seconds. Release disables only after magic close, otherwise it toggles and leaves the watchdog running. Exit disables if allowed, deregisters, and releases the I/O region.

## Dependencies
The driver depends on DMI, I/O-port access, miscdevice watchdog ABI, user-copy helpers, spinlocks, and legacy platform hardware conventions.

## Integration points
It registers directly on `WATCHDOG_MINOR`, not watchdog core. The `nowayout` module parameter controls whether exit and release may disable the ASR watchdog.

## Risks
Jasper base discovery uses direct PCI config mechanism I/O and contains comments about missing `pci_config_lock`, making concurrent access a concern. DMI string matching must be exact. Hardware timeout is fixed, so user-space cannot change it.

## Test/build signals
Build requires DMI and I/O-port support. Runtime testing should cover each ASR type's address setup, resource reservation conflicts, magic close, fixed timeout ioctl, nowayout exit behavior, and DMI miss handling.
