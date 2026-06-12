# Research: sources/linux/drivers/pci/hotplug/pciehp_hpc.c

## Purpose
This file implements the hardware-facing side of the PCI Express hotplug controller. It owns Slot Control and Slot Status register programming, command completion waits, interrupt or polling notification setup, link/presence checks, LED and power control, slot reset filtering, and controller allocation/release.

## Important APIs and Data Structures
The main exported entry points are `pcie_init()`, `pciehp_release_ctrl()`, `pcie_init_notification()`, `pcie_shutdown_notification()`, `pciehp_check_link_status()`, `pciehp_power_on_slot()`, `pciehp_power_off_slot()`, `pciehp_card_present_or_link_active()`, indicator helpers, and reset helpers. The central data structure is `struct controller` from `pciehp.h`, especially `ctrl_lock`, `state_lock`, `reset_lock`, `pending_events`, `slot_ctrl`, `cmd_busy`, `cmd_started`, `notification_enabled`, `inband_presence_disabled`, and cached device serial number `dsn`.

## Control Flow
`pcie_init()` allocates and initializes the controller, reads slot capabilities, applies Thunderbolt and DMI quirks, clears pending events, derives initial state from the subordinate bus, may disable in-band presence, and powers off an empty powered slot. Commands flow through `pcie_write_cmd()` or `pcie_write_cmd_nowait()`, both serialized by `ctrl_lock` and optionally waiting for command completion through interrupts or polling. Runtime events enter via `pciehp_isr()` or `pciehp_poll()`, are accumulated in `pending_events`, and are consumed by `pciehp_ist()`, which calls higher-level pciehp state handlers for button, power fault, disable, and presence/link changes.

## Dependencies
The file depends on PCIe capability accessors, runtime PM, threaded IRQs, DMI matching, kernel threads, PCI hotplug core state from `pciehp.h`, and generic PCI helpers in `../pci.h`. It also coordinates with AER/DPC paths through `pci_dpc_recovered()`, `pci_hp_spurious_link_change()`, and reset notification helpers.

## Integration Points
It is used by the PCIe port hotplug service driver as the controller backend. Higher-level hotplug policy calls its power, link, presence, and notification functions, while this file calls back into pciehp request handlers such as `pciehp_handle_presence_or_link_change()` and `pciehp_handle_disable_request()`.

## Risks
The highest-risk areas are races between real hotplug, reset-induced link flaps, runtime PM, command completion quirks, and MSI event re-reading. Incorrect event masking can miss removals or synthesize false hotplug. Broken presence detect hardware is handled through link-active fallback and in-band presence disable quirks, but those paths add probe delay and platform-specific behavior.

## Test and Build Signals
Build coverage requires `CONFIG_HOTPLUG_PCI_PCIE`. Runtime signals include successful IRQ or poll-thread setup, slot capability log output, hotplug add/remove events, absence of command timeout messages, and correct behavior across DPC/AER reset, secondary bus reset, suspend/resume, and surprise removal tests.
