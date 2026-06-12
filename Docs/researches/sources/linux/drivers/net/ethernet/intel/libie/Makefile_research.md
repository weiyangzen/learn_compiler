# Research: sources/linux/drivers/net/ethernet/intel/libie/Makefile

## Purpose
`libie/Makefile` maps libie Kconfig symbols to separate module objects for base Intel Ethernet helpers, admin queue helpers, and firmware logging helpers.

## Important APIs/Data Structures
- `obj-$(CONFIG_LIBIE) += libie.o` with `libie-y := rx.o`.
- `obj-$(CONFIG_LIBIE_ADMINQ) += libie_adminq.o` with `libie_adminq-y := adminq.o`.
- `obj-$(CONFIG_LIBIE_FWLOG) += libie_fwlog.o` with `libie_fwlog-y := fwlog.o`.

## Control Flow
Kbuild builds each module object only when its corresponding config symbol is enabled. The base library is independent from adminq and fwlog at object composition time.

## Dependencies
- Driven by `libie/Kconfig`.
- `rx.o` imports libeth concepts; `fwlog.o` depends on admin queue definitions and debugfs/adminq send callbacks.

## Integration Points
- `libie.o` provides packet-type LUTs in the `LIBIE` namespace.
- `libie_adminq.o` provides admin queue error string conversion in the `LIBIE_ADMINQ` namespace.
- `libie_fwlog.o` provides firmware logging lifecycle/data helpers in the `LIBIE_FWLOG` namespace.

## Risks
- Namespace imports must match object boundaries; moving files between modules can break modpost checks.
- Keeping adminq and fwlog separate allows drivers to avoid debugfs/fwlog overhead unless selected.

## Test/Build Signals
- Build signals are the creation of the expected module objects when each config symbol is enabled.
- `modpost` should validate exported symbols and namespace usage.
