# Research: sources/linux/drivers/net/dsa/mv88e6xxx/Kconfig

## Purpose

This Kconfig fragment defines build-time configuration options for the main Marvell 88E6xxx DSA switch fabric driver and its optional PTP and LED support. It explicitly describes the 88E6xxx driver as supporting most Marvell models except 88E6060.

## Important APIs/Data Structures

- `config NET_DSA_MV88E6XXX` is the tristate option that enables the main 88E6xxx driver.
- `config NET_DSA_MV88E6XXX_PTP` is a boolean option for hardware timestamping support.
- `config NET_DSA_MV88E6XXX_LEDS` is a boolean option for LED control support.
- Dependency/select relationships pull in `IRQ_DOMAIN`, DSA tag protocols, `PTP_1588_CLOCK`, `LEDS_CLASS`, and `LEDS_TRIGGERS` as appropriate.

## Control Flow

- Kconfig evaluation first exposes `NET_DSA_MV88E6XXX` only when `NET_DSA` is enabled.
- Enabling the main driver selects Marvell DSA tag protocol support (`NET_DSA_TAG_EDSA` and `NET_DSA_TAG_DSA`) and IRQ domain support.
- PTP is offered only when the 88E6xxx driver and PTP clock support can be linked in compatible built-in/module combinations.
- LED support defaults to enabled when dependencies allow it, but requires LED class support to be built in or compatible with the 88E6xxx module state.

## Dependencies

- Depends on the kernel DSA subsystem through `NET_DSA`.
- Selects DSA tag protocol implementations needed by the 88E6xxx switch family.
- Optional PTP depends on `PTP_1588_CLOCK`.
- Optional LED support depends on `LEDS_CLASS` and `LEDS_TRIGGERS`.

## Integration Points

- The Makefile in the same directory uses these symbols to include `mv88e6xxx.o`, PTP objects, and LED objects.
- DSA tag protocol selections ensure the packet tagging modules required by the driver are available.
- The help text separates this family driver from `mv88e6060.c`, which is built through a different option outside this fragment.
- Optional features alter object composition without changing the base switch fabric option.

## Risks

- Built-in versus module dependency expressions for PTP and LEDs are easy to get wrong; invalid combinations can produce link failures or missing symbols.
- `NET_DSA_MV88E6XXX_LEDS` defaults to `y`, so enabling LED dependencies may pull LED support into builds unexpectedly.
- The main option selects both EDSA and DSA tag protocols for broad family support; removing either selection could break boards that rely on that tag mode.
- The 88E6060 exclusion is only documented in help text, so users may choose the wrong Marvell option if board documentation is vague.

## Test/Build Signals

- Build signal: enabling `NET_DSA_MV88E6XXX=m` should produce the `mv88e6xxx` module and include only optional objects permitted by PTP/LED symbols.
- Configuration signal: `menuconfig` should hide PTP/LED options when their dependencies are unavailable.
- Link signal: built-in and module combinations with `PTP_1588_CLOCK` and `LEDS_CLASS` should avoid unresolved references.
- Runtime signal: systems with 88E6xxx switches should have required DSA taggers available automatically due to the `select` lines.
