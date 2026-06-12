# Research: sources/linux/drivers/platform/x86/intel/plr_tpmi.c

## Purpose
This auxiliary driver exposes Intel TPMI Power Limit Reasons status through debugfs. It reports die-level and per-CPU coarse/fine power-limit reason bits and allows clearing them.

## Important APIs/Data Structures
`struct tpmi_plr` stores debugfs state, die records, auxiliary device, notifier, and global debugfs lock. `struct tpmi_plr_die` stores MMIO base, mailbox lock, package/die IDs, and parent pointer. Reason-name arrays decode coarse and fine status bits.

## Control Flow
Probe obtains TPMI platform data, debugfs root, and resources, registers a TPMI notifier, maps each die resource, skips invalid headers, and creates `plr/domainN/status` files. Reading status prints die-level CPU reasons and iterates CPUs in the same package/domain, using a mailbox command to read per-core status. Writing boolean false clears die-level status and per-core mailbox status. Remove unregisters notifier and removes debugfs.

## Dependencies
The file depends on auxiliary bus, Intel TPMI/VSEC APIs, TPMI power-domain helpers, MMIO access, iopoll, debugfs, topology package IDs, bitmaps, mutexes, and notifier chains.

## Integration Points
It binds auxiliary ID `intel_vsec.tpmi-plr` and imports namespaces `INTEL_TPMI` and `INTEL_TPMI_POWER_DOMAIN`. Debugfs integration hangs under the TPMI device debugfs directory.

## Risks
Mailbox access is serialized per die and has a short timeout; failures abort status reads. Debugfs lifetime is coordinated with a TPMI core-exit notifier to avoid stale parent directories. CPU iteration covers `nr_cpu_ids` and filters by package and TPMI power-domain ID.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_PLR_TPMI`. Runtime signals include `debugfs/.../plr/domain*/status`, readable reason names, successful clearing by writing `0`, and no timeout errors from `PLR_MAILBOX_INTERFACE`.
