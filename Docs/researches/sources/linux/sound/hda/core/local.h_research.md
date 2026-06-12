# Research: sources/linux/sound/hda/core/local.h

## Purpose
`local.h` declares private HD-audio core helpers shared between implementation files in `sound/hda/core`. It is not a public driver API header; it connects bus, device, sysfs, and verb-execution internals.

## Important APIs/Data Structures
The header declares `hdac_dev_attr_groups`, widget sysfs helpers (`hda_widget_sysfs_init()`, `hda_widget_sysfs_reinit()`, `hda_widget_sysfs_exit()`), bus device management (`snd_hdac_bus_add_device()`, `snd_hdac_bus_remove_device()`), event queuing (`snd_hdac_bus_queue_event()`), and verb execution helpers (`snd_hdac_bus_exec_verb()`, `snd_hdac_exec_verb()`).

## Control Flow
There is no executable flow in this header. Its declarations allow source files such as sysfs, regmap, bus, and device code to call each other without exposing those interfaces outside the local core boundary.

## Dependencies
The declarations depend on HD-audio core types such as `struct hdac_device`, `struct hdac_bus`, `hda_nid_t`, and `u32`, which are provided by included users before or alongside this header.

## Integration Points
`sysfs.c` provides the widget sysfs functions and `hdac_dev_attr_groups`. Bus/device code provides add/remove, event, and verb helpers. `regmap.c` uses `snd_hdac_exec_verb()` to translate regmap operations into HDA verbs.

## Risks
Because this is a local contract, signature drift between declarations and implementations breaks the HDA core build. Misusing these helpers outside the intended locking or lifetime rules can cause sysfs lifetime bugs or verb races, but those rules are enforced in the implementation files rather than here.

## Test/Build Signals
The primary signal is compile-time: all HD-audio core objects must agree on these declarations. Runtime validation is indirect through codec enumeration, sysfs widget exposure, event delivery, and successful verb execution.
