# Research: sources/linux/samples/kobject/kobject-example.c

## Purpose

Simple kobject/sysfs sample creating `/sys/kernel/kobject_example` with integer attributes.

## Important APIs and Data Structures

Uses `kobject_create_and_add()`, `sysfs_create_group()`, `kobject_put()`, `struct kobj_attribute`, `__ATTR`, `sysfs_emit()`, and `kstrtoint()`.

## Control Flow

Init creates a kobject under `kernel_kobj` and creates an unnamed attribute group containing `foo`, `baz`, and `bar`. Show/store callbacks read and update static integers. Exit drops the kobject, removing the sysfs files.

## Dependencies

Depends on sysfs/kobject core, string comparison for shared baz/bar callbacks, and module lifecycle.

## Integration Points

Built with `CONFIG_SAMPLE_KOBJECT`; demonstrates static sysfs attributes on a simple kernel kobject.

## Risks

Static integers are not synchronized; sysfs permissions are sample-oriented; failure after kobject creation must call `kobject_put()` as implemented.

## Test and Build Signals

Build with kobject samples. Runtime signals are sysfs directory/files present, integer read/write behavior, and clean removal on unload.
