# Research: sources/linux/drivers/net/dsa/mv88e6xxx/Makefile

## Purpose

This Makefile defines the object composition for the Marvell 88E6xxx DSA switch fabric driver. It builds the aggregate `mv88e6xxx.o` object from core chip, global, port, PHY, PCS, switchdev, tracing, traffic-control, TCAM, optional PTP, and optional LED sources.

## Important APIs/Data Structures

- `obj-$(CONFIG_NET_DSA_MV88E6XXX) += mv88e6xxx.o` connects the aggregate driver object to the main Kconfig symbol.
- `mv88e6xxx-objs` lists always-built component objects such as `chip.o`, `devlink.o`, `global1.o`, `global2.o`, `phy.o`, `port.o`, `serdes.o`, `smi.o`, `switchdev.o`, `trace.o`, `tcflower.o`, and `tcam.o`.
- `mv88e6xxx-$(CONFIG_NET_DSA_MV88E6XXX_PTP)` conditionally adds `hwtstamp.o` and `ptp.o`.
- `mv88e6xxx-$(CONFIG_NET_DSA_MV88E6XXX_LEDS)` conditionally adds `leds.o`.
- `CFLAGS_trace.o := -I$(src)` adds the source directory include path for trace generation.

## Control Flow

- Kbuild includes this Makefile when descending into the `mv88e6xxx` directory.
- If `CONFIG_NET_DSA_MV88E6XXX` is disabled, no aggregate object is built.
- If enabled, Kbuild links all `mv88e6xxx-objs` into `mv88e6xxx.o`.
- Optional PTP and LED object lists are appended based on their Kconfig symbols.
- `trace.o` receives an explicit include path so tracing infrastructure can locate `trace.h`.

## Dependencies

- Depends on Kconfig symbols defined in `mv88e6xxx/Kconfig`.
- Assumes every listed `.o` has a corresponding source file in the directory.
- Depends on Kbuild aggregate-object semantics where `foo-objs` and `foo-y` style variables compose `foo.o`.
- Trace compilation depends on local trace headers being visible through `-I$(src)`.

## Integration Points

- The Makefile is the build bridge between the `NET_DSA_MV88E6XXX` option and the many internal implementation units of the driver.
- Optional feature Kconfig symbols directly change which translation units participate in the final driver object.
- The aggregate object is what upper-level networking Makefiles include for Marvell 88E6xxx support.
- The trace include flag supports Linux tracepoint conventions used by the driver's tracing source.

## Risks

- Missing an object in `mv88e6xxx-objs` can produce link errors or silently drop functionality from the aggregate driver.
- Optional objects must match Kconfig guards in the C code; otherwise configurations can either miss needed symbols or compile unused code.
- Object order can matter for initialization/linkage patterns in large aggregate drivers, so reordering should be deliberate.
- `CFLAGS_trace.o` is specific to tracing; removing it may break generated trace include resolution.

## Test/Build Signals

- Build signal: `CONFIG_NET_DSA_MV88E6XXX=y` or `m` should produce a single aggregate object with all always-built units.
- Optional-feature signal: enabling PTP should add `hwtstamp.o` and `ptp.o`; enabling LEDs should add `leds.o`.
- Trace signal: `trace.o` should compile without missing `trace.h`.
- Maintenance signal: adding a new source file for a required 88E6xxx subsystem must be reflected here or it will not be linked.
