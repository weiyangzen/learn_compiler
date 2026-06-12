# Research: sources/linux/drivers/rapidio/switches/idt_gen2.c

## Purpose
`idt_gen2.c` supports IDT CPS Gen.2 Serial RapidIO switches. It provides device-specific route-table operations, switch domain access, error-management initialization and handling, a switch error-log sysfs attribute, and RapidIO driver registration for supported Gen.2 device IDs.

## Important APIs/Data Structures
- Register constants for local routing table selection, error reporting, port/lane controls, domain, port-write info, soft reset, and error log reads.
- `idtg2_switch_ops` implements `.add_entry`, `.get_entry`, `.clr_table`, `.set_domain`, `.get_domain`, `.em_init`, and `.em_handle`.
- `idtg2_id_table` matches CPS/VPS/SPS Gen.2 device IDs from IDT.
- Sysfs attribute `errlog` reads entries from `IDT_ERR_RD`.

## Control Flow
- Probe locks `rdev->rswitch->lock`, refuses to overwrite existing switch ops, installs `idtg2_switch_ops`, disables default routing during enumeration, unlocks, and creates `errlog`.
- Route add/get/clear select a global or per-port table through `LOCAL_RTE_CONF_DESTID_SEL`, then operate on standard route select/port registers with IDT default/no-route encodings translated to `RIO_INVALID_ROUTE`.
- `idtg2_em_init()` configures port-write info, enables logical/transport and port error reporting, enables implementation-specific reporting, enables per-port logging, disables lane/AUX/config-block error reporting sources that are not wanted, sets error-log overwrite, and programs link timeout.
- `idtg2_em_handler()` reads standard EM detect registers, logs implementation-specific L/T and port errors, clears captured implementation-specific address/event registers, and lets common RapidIO port-write handling clear standard bits.
- Remove clears switch ops if still owned by this driver and removes the sysfs attribute.

## Dependencies
- RapidIO core route and device APIs plus private `../rio.h`.
- Public RapidIO register and ID definitions.
- Switch enumeration must allocate `rdev->rswitch` before probe.
- Common port-write handling in `rio.c` invokes `.em_handle`.

## Integration Points
- Provides switch-specific operations used by `rio_route_*()` wrappers in the core.
- `rio-scan.c` invokes `.em_init` for enumerated switches with EM capability.
- The `errlog` sysfs file supplements generic RapidIO device sysfs attributes.

## Risks
- Error-management programming is hardware-specific and broad; incorrect register values may suppress or overproduce port-write events.
- Route-table clear assumes 8-bit extended route entries and uses IDT default-route encoding.
- `errlog` drains log entries until zero or near a page boundary, so reading sysfs may consume diagnostic state.
- Probe assumes `rdev->rswitch` is valid for all matched devices.

## Test/Build Signals
- Built when `CONFIG_RAPIDIO_CPS_GEN2` selects `idt_gen2.o`.
- Registers via `device_initcall(idtg2_init)` and unregisters on module exit.
- Runtime validation includes driver binding, route add/get/clear, `errlog` reads, and port-write EM behavior on supported switches.
