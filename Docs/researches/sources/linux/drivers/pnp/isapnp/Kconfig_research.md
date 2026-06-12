# Research: sources/linux/drivers/pnp/isapnp/Kconfig

## Purpose
This Kconfig file enables ISA Plug and Play protocol support.

## Important APIs/data structures
`ISAPNP` is a bool option depending on `ISA` or on `HAS_IOPORT && COMPILE_TEST`.

## Control flow
When enabled, the PNP Makefile descends into `drivers/pnp/isapnp/` and builds the ISA PnP protocol implementation.

## Dependencies
Real use requires ISA I/O port access. The compile-test path permits broader build coverage on non-ISA platforms with I/O port support.

## Integration points
The symbol feeds the top-level PNP Makefile and the ISA PnP Makefile. The help text points users to ISA PnP userspace documentation.

## Risks
ISA PnP probing touches legacy I/O ports; enabling it on unsuitable hardware can be risky, which is partly controlled by the dependency and runtime disable parameters.

## Test/build signals
With `CONFIG_ISAPNP=y`, the build should enter the isapnp directory and compile its composite `pnp.o`.
