# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.h

## Purpose
`xe_hw_engine_class_sysfs.h` declares the sysfs initialization API for hardware engine class scheduler properties and defines the kobject wrapper used by sysfs callbacks.

## Important APIs/Data Structures
- `xe_hw_engine_class_sysfs_init(struct xe_gt *gt)` creates the sysfs tree for engine classes.
- `xe_hw_engine_timeout_in_range` validates timeout/duration values against min/max.
- `struct kobj_eclass` embeds a `struct kobject` and stores pointers to `xe_hw_engine_class_intf` and `xe_device`.
- Inline helpers `kobj_to_eclass` and `kobj_to_xe` recover those pointers from a kobject.

## Control Flow
- Sysfs init creates `kobj_eclass` instances for each class directory.
- Attribute show/store handlers use the inline helpers to find the scheduler property storage and device runtime-PM context.

## Dependencies
- Includes `<linux/kobject.h>`.
- Forward-declares `struct xe_gt` and `struct xe_hw_engine_class_intf`; `struct xe_device` is referenced by the wrapper type.

## Integration Points
- Included by sysfs implementation and GT setup code.
- The wrapper type is the bridge between generic sysfs callbacks and Xe engine-class scheduler state.

## Risks
- `kobj_to_eclass` and `kobj_to_xe` assume the kobject is embedded in `struct kobj_eclass`; using them on the `.defaults` child requires accessing `kobj->parent` first, as the implementation does.
- Header consumers need a visible declaration of `struct xe_device` from included context when compiling strict configurations.

## Test/Build Signals
- Build validation comes from sysfs implementation compiling with this wrapper type.
- Runtime validation is successful show/store dispatch to the correct engine class.
