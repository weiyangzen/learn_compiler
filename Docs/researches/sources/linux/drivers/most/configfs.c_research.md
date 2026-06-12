# Research: sources/linux/drivers/most/configfs.c

## Purpose

`configfs.c` implements the configfs control plane for the MOST driver stack. It lets users create link items for MOST devices/channels and components, set channel configuration values, create/destroy links, and manage sound-card grouping before handing link operations to the MOST core.

## Important APIs/Data Structures

- `struct mdev_link` represents one configfs link item, including requested device, channel, component, link name, component parameters, datatype, direction, buffer sizes, packet settings, DBR size, flags, and list node.
- `set_config_val[]` is the ordered table that applies per-link configuration through `most_set_cfg_*()` core APIs before `most_add_link()`.
- `struct most_common` represents common configfs subsystems for cdev, net, and video components.
- `struct most_snd_grp` and `struct most_sound` support grouped sound configuration and `create_card` completion.
- Exported functions `most_register_configfs_subsys()`, `most_deregister_configfs_subsys()`, and `most_interface_register_notify()` connect component registration and interface hotplug to configfs state.

## Control Flow

- `configfs_init()` initializes the static configfs groups, mutexes, and tracking lists.
- Component modules call `most_register_configfs_subsys()`, which chooses a subsystem by component name and registers it with configfs.
- Creating an item under `most_cdev`, `most_net`, or `most_video` allocates `mdev_link`, gets the component module, initializes the item, infers the component name from the parent group, and records the link name.
- Stores for attributes validate directions/datatypes, parse numeric values, trim strings, and update `mdev_link`.
- Writing true to `create_link` applies all config values, calls `most_add_link()`, adds the link to `mdev_link_list`, and marks the link created.
- Writing true to `destroy_link` calls `most_remove_link()`, removes the item from `mdev_link_list`, and marks it destroyed.
- Releasing a link item removes the core link unless it was already destroyed, removes it from the list, and frees it.
- For sound, creating a group enforces that previous sound-card groups have completed, and writing true to `create_card` calls `most_cfg_complete("sound")`.
- `most_interface_register_notify()` replays saved links for an interface name when a MOST interface appears and completes sound configuration if needed.

## Dependencies

- Kernel configfs, module reference, list, string, allocation, and init APIs.
- MOST core APIs from `<linux/most.h>`: `most_set_cfg_*()`, `most_add_link()`, `most_remove_link()`, and `most_cfg_complete()`.
- Static component names are hardcoded as `cdev`, `net`, `video`, and `sound`.

## Integration Points

- Built into `most_core` through the MOST Makefile.
- Called by MOST core init through `configfs_init()`.
- Called by component modules when registering/deregistering configfs subsystems.
- Receives interface registration notifications from `most_register_interface()` in `core.c`.

## Risks

- `mdev_link_list` is global and manipulated without an explicit lock in this file; configfs serialization may be relied on, but interface hotplug replay can interact with user-driven link creation/destruction.
- `destroy_link_store()` calls `list_del(&mdev_link->list)` whenever the global list is non-empty, not only when this link is known to be linked.
- `create_link_store()` records links even if `most_add_link()` returned `-ENODEV`, allowing replay on later interface registration by design, but other failures are surfaced.
- String stores mostly use `strscpy()`, while validated direction/datatype use `strcpy()` after checking expected short strings.
- Module references are acquired when configfs items/groups are made and released through disconnect notifications; missed disconnects would pin modules.

## Test/Build Signals

- Build coverage should include `CONFIGFS_FS` and all component names that register configfs subsystems.
- Configfs tests should create cdev/net/video link items, set all attributes, create and destroy links, remove items without explicit destroy, and replay deferred links after interface registration.
- Sound tests should enforce one incomplete group at a time and verify `create_card` invokes component `cfg_complete`.
- The local source lines around `mdev_link_num_buffers_show()` are syntactically normal in the checked file; this file is still a useful compile target because configfs attribute macros and exported MOST APIs must resolve together.
