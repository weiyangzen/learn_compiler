# Research: sources/linux/mm/damon/sysfs-common.h

## Purpose
This header declares shared DAMON sysfs objects and cross-file functions used by the main sysfs hierarchy and the scheme-specific sysfs implementation.

## Important APIs/Data Structures
- `extern struct mutex damon_sysfs_lock` defines the common serialization primitive.
- `struct damon_sysfs_ul_range` wraps a kobject plus unsigned long `min`/`max` values.
- `struct damon_sysfs_schemes` is the exported schemes directory container with an array of scheme objects and count.
- Function declarations cover range allocation, scheme directory management, scheme-to-DAMON conversion, stats refresh, tried-region population/clearing, quota goal commits, and effective quota refresh.

## Control Flow
`sysfs.c` includes this header to build contexts and call scheme operations without knowing scheme internals. `sysfs-schemes.c` defines the scheme functions and the `damon_sysfs_schemes_ktype`. `sysfs-common.c` defines the range helper and lock declared here.

## Dependencies
The header depends on `<linux/damon.h>` for DAMON core structures and `<linux/kobject.h>` for sysfs object types. It intentionally forward-declares `struct damon_sysfs_scheme` by using pointers in `struct damon_sysfs_schemes`.

## Integration Points
This is the boundary between three files: generic sysfs tree construction in `sysfs.c`, scheme tree construction/translation in `sysfs-schemes.c`, and common range/locking code in `sysfs-common.c`. It also exposes functions used by DAMON command callbacks for stats, quota goals, effective quotas, and tried regions.

## Risks
Any mismatch between this header and the definitions in the implementation files breaks sysfs build linkage. Because `struct damon_sysfs_scheme` remains opaque here, callers must not inspect scheme internals directly. Locking expectations are mostly conventional rather than enforced by types.

## Test/Build Signals
Compile-time linkage validates the declarations. Runtime coverage comes from DAMON sysfs initialization and commands that call the declared functions. The `CONFIG_DAMON_SYSFS_KUNIT_TEST` suite exercises part of the sysfs-to-DAMON target conversion path.
