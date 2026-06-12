# Research: sources/linux/drivers/hwtracing/coresight/coresight-cti-core.c

## Purpose
This file implements the CoreSight Cross Trigger Interface helper driver. It owns CTI hardware programming, CTI enable reference counting, CTI-to-device association maintenance, and AMBA registration.

## Important APIs and Data Structures
- `ect_net` is the global list of CTI devices connected through CTM, protected by `ect_mutex`.
- `cti_write_all_hw_regs()` writes cached CTI channel, gate, ASIC control, and appset registers to hardware.
- `cti_enable_hw()` and `cti_disable_hw()` claim/disclaim hardware and maintain `enable_req_count`.
- `cti_add_connection_entry()` and `cti_allocate_trig_con()` build CTI trigger-connection data.
- Channel APIs include `cti_channel_trig_op()`, `cti_channel_gate_op()`, and `cti_channel_setop()`.
- Association helpers link CTI trigger connections to CoreSight devices and add CTI as a CoreSight helper.

## Control Flow
Probe maps the AMBA resource, initializes CTI defaults from `CORESIGHT_DEVID`, parses platform data and trigger connections, builds dynamic sysfs groups, registers a CoreSight helper, then adds the CTI to `ect_net` and fixes cross references. Runtime enable claims the device and writes all cached programming only on the first enable; additional enables increment the refcount. Disable decrements the refcount and disables/disclaims hardware when it reaches zero. Module init registers the AMBA driver and installs CTI association callbacks into the CoreSight core.

## Dependencies
The driver depends on CoreSight private APIs, AMBA, PM runtime, CPU PM/hotplug headers, raw spinlocks, firmware-derived CTI platform data, CTI sysfs creation, and CoreSight claim/link/helper APIs.

## Integration Points
CoreSight path code treats CTI as a helper subtype `CORESIGHT_DEV_SUBTYPE_HELPER_ECT_CTI`. Association callbacks let CTIs discovered before or after their target CoreSight devices create bidirectional sysfs links and helper links. Sysfs calls into exported channel APIs to mutate cached CTI programming.

## Risks
Cached register state must remain coherent with write-through sysfs operations and enable-time full programming. Trigger output filtering can reject user requests unexpectedly if platform data marks outputs unsafe. Association relies on firmware node names before `coresight_device` objects exist, so naming mismatches can leave connections unlinked. Refcount imbalance returns errors or leaves hardware enabled.

## Test and Build Signals
Build signals include AMBA CTI IDs and sysfs/platform helper linkage. Runtime signals include CTI probe logs, `triggersN` sysfs groups, helper links from associated CoreSight devices, enable count changes via sysfs or path activation, and hardware register changes after channel attach/gate/set operations.
