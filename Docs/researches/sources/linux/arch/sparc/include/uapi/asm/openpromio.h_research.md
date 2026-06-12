# Research: sources/linux/arch/sparc/include/uapi/asm/openpromio.h

## Purpose
Exports Solaris/SunOS and BSD-style `/dev/openprom` ioctl interfaces for SPARC PROM tree access.

## Important APIs/Data Structures
- `struct openpromio` and ioctl constants `OPROMGETOPT` through `OPROMGETBOOTARGS`, plus Linux extensions `OPROMSETCUR`, `OPROMPCI2NODE`, and `OPROMPATH2NODE`.
- `OPROMCONS_*` values describe console capabilities returned by `OPROMGETCONS`.
- `struct opiocdesc` and BSD-style ioctls `OPIOCGET`, `OPIOCSET`, `OPIOCNEXTPROP`, `OPIOCGETOPTNODE`, `OPIOCGETNEXT`, and `OPIOCGETCHILD` expose an alternate property-access API.

## Control Flow
Userspace packages PROM property names, buffers, and node identifiers into these structures, then uses ioctl calls to walk the firmware tree or fetch/set properties. The Linux extension ioctls primarily manipulate the current node selection used by later operations.

## Dependencies
Depends on compiler/user-pointer annotations and `<linux/ioctl.h>`.

## Integration Points
Consumed by the SPARC openprom driver and by PROM-inspection tools used for diagnostics or compatibility.

## Risks
Firmware access is powerful and hardware-specific. The large `OPROMMAXPARAM` flexible-array interface requires careful size handling in both userspace and kernel. ABI numbers intentionally match SunOS/Solaris, so compatibility must not drift.

## Test/Build Signals
Build signal is exported-header compile coverage. Runtime validation comes from working PROM property enumeration and console-query tools.
