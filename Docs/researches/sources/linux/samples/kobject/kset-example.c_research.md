# Research: sources/linux/samples/kobject/kset-example.c

## Purpose

Kset and custom ktype sample creating several dynamically allocated kobjects with default attribute groups.

## Important APIs and Data Structures

Defines `struct foo_obj`, custom `struct foo_attribute`, `sysfs_ops`, `foo_release`, `struct kobj_type`, `__ATTRIBUTE_GROUPS`, `kset_create_and_add()`, `kobject_init_and_add()`, `kobject_uevent()`, and `kobject_put()`.

## Control Flow

Init creates `kset_example`, then creates `foo`, `bar`, and `baz` objects assigned to that kset. Each object gets default attributes except the attribute whose name matches the object, as filtered by `is_visible`. Store/show callbacks map attributes to fields in the containing object. Exit puts each object and unregisters the kset.

## Dependencies

Depends on kobject/kset/sysfs core, slab allocation, uevent emission, string comparison, and release-callback lifetime rules.

## Integration Points

Built with `CONFIG_SAMPLE_KOBJECT`; demonstrates dynamic kobjects parented by a kset and custom attribute dispatch.

## Risks

A release callback is mandatory for allocated kobjects; partial init failures must destroy previously created objects; attributes are unsynchronized sample state.

## Test and Build Signals

Build with kobject samples. Runtime signals are `/sys/kernel/kset_example/{foo,bar,baz}` with filtered attributes, uevents on creation, read/write behavior, and no lifetime warnings on unload.
