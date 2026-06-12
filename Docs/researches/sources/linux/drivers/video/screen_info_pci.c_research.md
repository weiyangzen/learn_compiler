# Research: sources/linux/drivers/video/screen_info_pci.c

## Purpose
This file associates firmware linear framebuffer information with PCI display devices and tracks framebuffer relocation when PCI BARs move. It helps system framebuffer code find the PCI owner of the firmware display aperture.

## Important APIs/Data Structures
The exported API is `screen_info_pci_dev()`. Static state records the matched display `pci_dev`, BAR index, original resource start, and framebuffer offset inside the BAR. A PCI fixup hook `screen_info_fixup_lfb()` runs for display-class devices.

## Control Flow
During PCI header fixups, `screen_info_fixup_lfb()` skips if a match already exists, checks that the firmware video type has a linear framebuffer, converts the firmware bus address range into a CPU resource, finds the matching PCI resource, and stores the device/BAR/offset metadata. Later `screen_info_apply_fixups()` compares the current BAR start to the original start; if relocated and still valid for the framebuffer size, it updates the global screen_info base, otherwise it warns that the firmware framebuffer is disabled. `screen_info_pci_dev()` converts screen_info resources and searches display-class PCI devices for a containing memory resource.

## Dependencies
The file depends on PCI resource APIs, sysfb primary display state, generic `screen_info_resources()`, linear framebuffer helpers, and PCI fixup macros.

## Integration Points
It integrates firmware framebuffer handling with PCI device enumeration and relocation. Callers can use `screen_info_pci_dev()` to attach sysfb or firmware framebuffer state to the owning display device.

## Risks
Only the first matching framebuffer PCI device is stored. Relocation validity depends on offset and size arithmetic; invalid relocation disables the firmware framebuffer. The helper returns `NULL` for "not found" and `ERR_PTR()` for actual resource derivation errors, so callers must distinguish both.

## Test/Build Signals
Build signals are the PCI fixup declaration and exported symbol. Runtime validation requires firmware LFB screen_info, a PCI display BAR containing the aperture, BAR relocation, and correct base update or warning on invalid relocation.
