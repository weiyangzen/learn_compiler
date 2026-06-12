# Research: sources/linux/arch/powerpc/platforms/powernv/opal-powercap.c

## Purpose
`opal-powercap.c` exports OPAL power-cap controls as sysfs groups under `/sys/firmware/opal/powercap`, allowing userspace to read minimum/maximum/current power-cap values and update the current cap when firmware allows it.

## Important APIs/Data Structures
- `struct powercap_attr`: couples an OPAL handle with a `kobj_attribute`.
- `struct pcap`: per-child-node sysfs attribute group and attribute array.
- `powercap_show()` / `powercap_store()`: async OPAL get/set wrappers serialized by `powercap_mutex`.
- `powercap_add_attr()`: helper that initializes individual sysfs attributes.

## Control Flow
- `opal_powercap_init()` finds `ibm,opal-powercap`, allocates one `struct pcap` per child node, creates `powercap_kobj`, then scans child properties.
- For each child, properties `powercap-min`, `powercap-max`, and `powercap-current` are interpreted as OPAL handles rather than values.
- The code constructs a named sysfs group from the DT child name and attaches read-only files for min/max and read-write for current.
- Reads and writes acquire an OPAL async token, issue the firmware call, optionally wait for async completion, translate return codes through `opal_error_code()`, and release the token.

## Dependencies
- OPAL async completion infrastructure and powercap firmware APIs.
- Linux kobject/sysfs, OF traversal, mutexes, and dynamic allocation.

## Integration Points
- Called from `opal_init()` once `opal_kobj` exists.
- User-facing interface lives under the OPAL firmware sysfs tree.

## Risks
- Partial construction has multiple cleanup paths and can leak already-created sysfs groups if later group creation fails.
- The DT properties are control handles; misdescribing them would expose the wrong firmware objects.
- Writes are only lightly validated by `kstrtoint()`, leaving range enforcement to firmware.

## Test/Build Signals
- Successful init yields `/sys/firmware/opal/powercap/<node>/powercap-*`.
- Failures to create the kobject or groups are logged with warnings.
