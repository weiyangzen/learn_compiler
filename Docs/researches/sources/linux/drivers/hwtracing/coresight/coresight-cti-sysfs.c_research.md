# Research: sources/linux/drivers/hwtracing/coresight/coresight-cti-sysfs.c

## Purpose
This file defines the CTI sysfs interface. It exposes CTI enable/power state, management registers, cached programming registers, channel trigger operations, trigger filters, channel state, and dynamically generated trigger connection metadata.

## Important APIs and Data Structures
- Static groups expose base attributes, `mgmt`, `regs`, and `channels`.
- `coresight_cti_reg_show()` and store helpers access management/integration registers with PM runtime.
- Cached register helpers expose `inout_sel`, `inen`, `outen`, `gate`, `asicctl`, `appset`, `appclear`, and `apppulse`.
- Channel mutation attributes call `cti_channel_trig_op()`, `cti_channel_gate_op()`, and `cti_channel_setop()`.
- Dynamic `triggersN` groups use `dev_ext_attribute` to bind sysfs files to `struct cti_trig_con`.
- `cti_create_cons_sysfs()` combines static and dynamic groups for CTI registration.

## Control Flow
CTI probe calls `cti_create_cons_sysfs()` after platform parsing has populated trigger connections. The function allocates a group pointer table, installs static groups, and creates a dynamic group per connection with name/signals/types attributes. At runtime, sysfs writes parse integers or channel/trigger pairs, validate through CTI core APIs, update cached state, and write through to hardware if enabled. Reads return either hardware state when active or cached values when inactive.

## Dependencies
It depends on Linux sysfs/device/PM runtime helpers, CTI core exported functions, CTI register definitions from `coresight-cti.h`, CoreSight management register offsets, and signal type constants matching the DT binding enum order.

## Integration Points
The static group array is exported as `coresight_cti_groups` for CTI core registration. Sysfs enable calls `cti_enable()` and `cti_disable()`, so user control shares the same hardware refcount path as CoreSight helper enablement. Dynamic groups render platform-parsed connection data from `coresight-cti-platform.c`.

## Risks
Direct register sysfs writes can alter hardware while bypassing higher-level semantic checks. Some show functions use `sprintf()`-style accumulation and depend on sysfs buffer sizing. Cached values can differ from hardware if external agents modify registers. `asicctl` visibility depends on hardware detection, so userspace must handle missing files.

## Test and Build Signals
Runtime signals include presence of CTI sysfs groups, successful enable/power toggles, register reads under runtime PM, channel attach/detach effects in `chan_xtrigs_*`, trigger filter enforcement, and correct dynamic `triggersN` names and bitmaps.
