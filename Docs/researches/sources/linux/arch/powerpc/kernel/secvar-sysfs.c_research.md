# Research: sources/linux/arch/powerpc/kernel/secvar-sysfs.c

## Purpose
This file exposes PowerPC secure variables to user space under `/sys/firmware/secvar`, mapping firmware-backed secure-variable operations into per-variable sysfs objects.

## Important APIs/Data Structures
- Top-level objects `secvar_kobj` and `secvar_kset` that anchor `/sys/firmware/secvar` and its `vars` subtree.
- Attribute handlers `format_show()`, `size_show()`, `data_read()`, and `update_write()`.
- `secvar_ktype` and `secvar_attr_group`: define the per-variable sysfs layout (`size`, binary `data`, binary `update`).
- Enumeration helpers `secvar_sysfs_load()` and `secvar_sysfs_load_static()`.

## Control Flow
- `secvar_sysfs_init()` runs as a late initcall. It requires `secvar_ops` to already be registered.
- It creates `/sys/firmware/secvar`, adds the top-level `format` attribute, creates the `vars` kset, queries the backend maximum object size, and optionally creates the deprecated PLPKS config symlink.
- Variable names are either enumerated dynamically through `secvar_ops->get_next()` or loaded from a static `var_names` list.
- For each variable, `add_var()` creates a child kobject exposing its size plus `data` and `update` binary attributes.
- Reads call `secvar_ops->get()` once for size and again for data; writes call `secvar_ops->set()`.

## Dependencies
- The `secvar_operations` backend registered through `secvar-ops.c`.
- Kobject/sysfs infrastructure and firmware kobject roots.
- Optional PLPKS integration through `plpks_config_create_softlink()`.

## Integration Points
- User space secure-boot tooling reads and updates variables via sysfs.
- Backend firmware drivers provide the actual format, enumeration, get/set, and size semantics through `secvar_ops`.

## Risks
- Sysfs binary writes are limited to `PAGE_SIZE`, and the file explicitly warns if the backend supports larger objects.
- Initialization aborts on enumeration or object-creation failures, leaving the tree partially unavailable.
- The code assumes backend registration and backend semantics are stable by late init time.

## Test/Build Signals
- Registered with `late_initcall(secvar_sysfs_init)`.
- Successful build/use depends on a backend implementing `secvar_operations`.
- Runtime validation is visible as populated `/sys/firmware/secvar` entries and correct read/write behavior; there are no dedicated tests here.
