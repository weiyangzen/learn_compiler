# Research: sources/linux/drivers/net/dsa/hirschmann/Makefile

## Purpose
This Makefile defines how the Hirschmann Hellcreek DSA driver is built. It creates one composite object, `hellcreek_sw`, from the core switch driver plus PTP and hardware timestamping support files.

## Important APIs and data structures
- `obj-$(CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK) += hellcreek_sw.o` ties the composite object to the Kconfig symbol.
- `hellcreek_sw-objs := hellcreek.o` starts the object list with the core DSA/platform driver.
- Additional object members are `hellcreek_ptp.o` and `hellcreek_hwtstamp.o`.

## Control flow
Make has no runtime control flow. At kernel build time, the Kbuild system emits `hellcreek_sw.o` as built-in or module according to `CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK`, linking the three listed translation units into one driver artifact.

## Dependencies
The Makefile depends on the Kconfig symbol being defined in the same directory's `Kconfig`. The object list assumes `hellcreek.c`, `hellcreek_ptp.c`, and `hellcreek_hwtstamp.c` are present and mutually compatible through `hellcreek.h`, `hellcreek_ptp.h`, and `hellcreek_hwtstamp.h`.

## Integration points
- The resulting module/object contains the platform driver declared in `hellcreek.c`.
- PTP and timestamping symbols referenced by the DSA ops table are resolved inside the same composite object.
- Kconfig dependencies supply the external subsystems required by all three object files.

## Risks
- Omitting any helper object would leave unresolved symbols for PTP or timestamping callbacks used by `hellcreek.c`.
- Because all subsystem files are unconditionally part of `hellcreek_sw`, partial builds without PTP, LED, or taprio support are intentionally not supported and are guarded only by Kconfig.

## Test/build signals
Build signals are straightforward: enabling `CONFIG_NET_DSA_HIRSCHMANN_HELLCREEK` should compile and link exactly the three Hellcreek source files into `hellcreek_sw`. Module builds should produce a single Hellcreek switch module containing core, PHC, LED, and timestamping logic.
