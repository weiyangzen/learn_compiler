# Research: sources/linux/net/mctp/Makefile

## Purpose
The MCTP `Makefile` describes how the protocol core and optional test helper object are built.

## Important APIs/Data Structures
- `obj-$(CONFIG_MCTP) += mctp.o` builds the aggregate MCTP object.
- `mctp-objs := af_mctp.o device.o route.o neigh.o` defines the core object composition.
- `obj-$(CONFIG_MCTP_TEST) += test/utils.o` adds KUnit helper code when tests are enabled.

## Control Flow
- Build inclusion is entirely controlled by Kconfig symbols.
- Route and socket test C files are included directly by `route.c` and `af_mctp.c`; only shared test utilities are compiled as a separate object.

## Dependencies
- Depends on `sources/linux/net/mctp/Kconfig` symbols.
- Relies on each object file’s internal init/exit registration ordering through `af_mctp.c`.

## Integration Points
- Produces the MCTP core module/built-in object consumed by the kernel networking stack.
- Adds `test/utils.o` for KUnit suites under `CONFIG_MCTP_TEST`.

## Risks
- Adding a new core source requires updating `mctp-objs`; otherwise it will not link into the aggregate object.
- Tests included through source inclusion rather than the Makefile can be missed when reasoning only from object lists.

## Test/Build Signals
- A successful `CONFIG_MCTP=y` build links `af_mctp.o`, `device.o`, `route.o`, and `neigh.o`.
- A successful `CONFIG_MCTP_TEST=y` build also compiles `test/utils.o`.
