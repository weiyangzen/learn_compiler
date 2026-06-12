# Research: sources/linux/drivers/platform/x86/intel/pmt/crashlog.c

## Purpose
`crashlog.c` implements the Intel PMT crashlog auxiliary driver. It discovers supported crashlog PMT regions, exposes crashlog data through the PMT class binary file, and adds sysfs controls for enabling, triggering, clearing, consuming, and rearming crashlog capture depending on crashlog type/version.

## Important APIs/Data Structures
- Discovery macros decode control, GUID, base, size, access type, crashlog type, and version fields.
- `struct crashlog_status`, `struct crashlog_control`, and `struct crashlog_info` describe version-specific status/control bits and sysfs attribute groups.
- `struct crashlog_entry` embeds `struct intel_pmt_entry` as its first member and adds a control mutex plus selected crashlog metadata.
- `crashlog_type1_ver0` and `crashlog_type1_ver2` define supported OOBMSM versions.
- `pmt_crashlog_ns` is the PMT namespace passed to the class layer.
- `pmt_crashlog_aux_driver` binds to auxiliary devices named `intel_vsec.crashlog`.

## Control Flow
Probe allocates a flexible `pmt_crashlog_priv` sized for all VSEC resources, then iterates resources. For each resource, `intel_pmt_dev_create()` maps the discovery table and calls `pmt_crashlog_header_decode()`. Header decode filters unsupported crashlog type/version combinations by returning a positive value, initializes the mutex, selects version metadata, fills the PMT header, and attaches the version-specific sysfs group. Successfully decoded entries are counted. On failure, probe removes already-created entries.

Sysfs store paths parse booleans, take `control_mutex`, validate current status where needed, and set control bits through `pmt_crashlog_rmw()`, which masks trigger bits before writing. Remove destroys PMT devices and mutexes.

## Dependencies
The file depends on auxiliary bus, Intel VSEC, PMT class helpers, PCI/VSEC resources, mutexes, sysfs parsing, and MMIO reads/writes.

## Integration Points
The PMT class provides the common device, MMIO mapping, binary file, and ID allocation. VSEC creates the auxiliary device. Userspace interacts through `/sys/class/intel_pmt/crashlog*` common attributes, binary `crashlog` files, and version-specific control attributes.

## Risks
Version-specific control bits are not interchangeable; wrong selection can set incorrect hardware bits. Returning positive `1` from header decode intentionally means "skip unsupported entry", so callers must preserve that convention. Control writes are serialized per crashlog entry, but hardware state can still change asynchronously.

## Test/Build Signals
Build signals include `pmt_crashlog.o` with `INTEL_VSEC` and PMT class enabled. Runtime signals include auxiliary probe, creation of `crashlogN` class devices, visible version-appropriate attributes, and expected errors such as `-EBUSY` when disabled or `-EEXIST` when a log is already complete.
