# Research: sources/linux/drivers/media/pci/zoran/videocodec.c

## Purpose
This file implements a small internal registry/attachment layer for Zoran hardware codecs. Codec implementations register template `struct videocodec` objects, and the Zoran PCI master attaches compatible codec instances based on requested flags.

## Important APIs/Data Structures
`struct codec_list` tracks registered codec templates, attachment count, and a linked list of active attachments. `struct attached_list` records cloned codec instances attached to masters. Public APIs are `videocodec_register()`, `videocodec_unregister()`, `videocodec_attach()`, `videocodec_detach()`, and `videocodec_debugfs_show()`.

## Control Flow
`videocodec_register()` appends a codec template to the global `codeclist_top` list. `videocodec_attach()` scans templates, checks that the registered codec contains all flags requested by the master, clones the template with `kmemdup()`, appends an instance suffix to its name, assigns `master_data`, calls codec `setup()`, and tracks it in the template's attachment list. `videocodec_detach()` finds the instance, calls `unset()`, clears `master_data`, removes list nodes, frees the clone, and decrements the attached count. `videocodec_unregister()` refuses to remove templates with active attachments.

## Dependencies
It depends on `videocodec.h` for codec/master contracts and on `zoran.h` debug helpers via inline conversion from master data to `struct zoran`. It relies on codec implementations to provide valid `setup()` and `unset()` callbacks.

## Integration Points
`zoran_card.c` initializes codec templates and calls `videocodec_attach()` for each card's codec/VFE. `zoran_debugfs_show()` calls `videocodec_debugfs_show()` to list registered templates and attached masters.

## Risks
The registry is a global unsynchronized linked list; it assumes driver initialization/probe/remove ordering avoids concurrent mutation races. `videocodec_register()` logs through `videocodec_to_zoran()` even for template codecs whose `master_data` may not be meaningful, so the call context must be as expected. Attach compatibility is flag-based, not type-first, so `zoran_probe()` performs a later type check.

## Test/Build Signals
Builds validate all callback signatures. Runtime signals include successful codec attach during probe, debugfs listing of slave templates and master attachments, and `-EBUSY` on unregister if codec instances remain attached.
