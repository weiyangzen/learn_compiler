# Research: sources/linux/kernel/module/sysfs.c

## Purpose
This file creates and tears down `/sys/module/<name>` objects for loaded modules, including parameter files, modinfo attributes, holders links, section address files, and note-section files.

## Important APIs/Data Structures
Primary APIs are `mod_sysfs_setup()`, `mod_sysfs_teardown()`, and `init_param_lock()`. Internal structures include `module_sect_attrs` and `module_notes_attrs`. Important helpers are `mod_sysfs_init()`, `module_add_modinfo_attrs()`, `add_usage_links()`, `add_sect_attrs()`, and `add_notes_attrs()`.

## Control Flow
`mod_sysfs_setup()` initializes the module kobject, creates the `holders` directory, sets up parameter sysfs entries, creates modinfo attributes, adds dependency links, creates section address attributes, and creates note section files. Each step has a reverse-order error path. Teardown removes usage links, modinfo attributes, params, driver/holder kobjects, notes, sections, and finally the module kobject. Section reads hide addresses unless `kallsyms_show_value()` allows them.

## Dependencies
The file depends on sysfs, kobjects, module kset/type definitions, module parameters, kallsyms pointer policy, slab allocation, and `module_mutex` for dependency links. Section and notes attributes depend on `CONFIG_KALLSYMS`.

## Integration Points
`main.c` invokes `mod_sysfs_setup()` near the end of load before running module init and `mod_sysfs_teardown()` during free. `modinfo_attrs` are defined in `main.c` and copied here for per-module sysfs attributes.

## Risks
Sysfs setup is multi-stage and must unwind exactly to avoid dangling kobjects or leaked attributes. Section and note attributes share section-name storage, so allocation and freeing order matters. Address visibility must preserve kernel pointer restrictions.

## Test/Build Signals
Build inclusion requires `CONFIG_SYSFS`. Runtime signals include `/sys/module/<module>/` with expected attributes, `holders/`, `parameters/`, optional `sections/`, and optional `notes/`. Load failure during sysfs setup should unwind cleanly.
