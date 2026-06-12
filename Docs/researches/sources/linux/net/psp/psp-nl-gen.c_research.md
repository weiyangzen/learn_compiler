# Research: sources/linux/net/psp/psp-nl-gen.c

## Purpose

`psp-nl-gen.c` is generated YNL generic netlink source for the PSP family. It defines attribute policies, split operation tables, multicast groups, and the `genl_family` descriptor.

## Important APIs and Data Structures

The file exports `psp_keys_nl_policy` for nested key attributes and defines per-command policies for device get/set, key rotate, RX association, TX association, and stats get. `psp_nl_ops[]` maps PSP commands to generated pre/post hooks and handwritten doit/dumpit handlers. `psp_nl_mcgrps[]` declares `"mgmt"` and `"use"` multicast groups. `psp_nl_family` is the registered generic netlink family descriptor.

## Control Flow

There is no direct request handling logic here. Generic netlink dispatch uses `psp_nl_family` to validate attributes, optionally call `psp_device_get_locked()` or `psp_assoc_device_get_locked()`, invoke the corresponding `psp_nl_*` handler, and then call `psp_device_unlock()` for locked doit operations. Dump operations bypass pre/post locking where listed.

## Dependencies

The generated code depends on generic netlink, netlink attribute policies, `uapi/linux/psp.h`, declarations in `psp-nl-gen.h`, and handwritten handlers implemented in other PSP files.

## Integration Points

`psp_main.c` registers this family during subsystem init. Handwritten PSP netlink code must implement every handler and lock hook named in the ops table. Userspace management tools interact with the PSP kernel subsystem through this family.

## Risks

Generated code must stay synchronized with the YAML spec and UAPI command/attribute enums. Policy mistakes can admit invalid PSP configuration or reject valid userspace messages. Because `parallel_ops = true`, handler locking in the pre/post hooks must serialize per-device state correctly.

## Test and Build Signals

Build should verify generated declarations match handwritten definitions. Runtime tests should issue every PSP generic netlink command, verify policy rejection for invalid IDs/versions/masks, dump devices/stats, and subscribe to both multicast groups.
