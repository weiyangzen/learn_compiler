# Research: sources/linux/drivers/infiniband/ulp/isert/Makefile

## Purpose

`isert/Makefile` connects the iSER target Kconfig symbol to the implementation object. It is the Kbuild fragment that causes `ib_isert.c` to compile and link when `CONFIG_INFINIBAND_ISERT` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_INFINIBAND_ISERT) += ib_isert.o` is the single build rule.
- The file uses the GPL-2.0-only SPDX tag and no custom compiler flags.

## Control Flow

There is no runtime control flow. Kbuild expands `obj-y` or `obj-m` based on the tristate value of `CONFIG_INFINIBAND_ISERT`, producing a built-in object or module object.

## Dependencies

This file depends on the Kconfig symbol declared in `isert/Kconfig` and on `ib_isert.c` existing in the same directory. Transitive compile dependencies are all declared by the implementation source and its headers.

## Integration Points

- Integrates with the parent RDMA ULP Makefile that descends into the `isert` directory.
- Consumes the configuration state established by `isert/Kconfig`.
- Produces the object that registers the `IB/iSER` target transport in `ib_isert.c`.

## Risks

- If the object name diverges from the source file or module init implementation, the driver will not be built.
- Because there are no per-object CFLAGS, include path assumptions must be satisfied by normal kernel include paths.
- Multi-object refactoring would require updating this file or symbols would be omitted from the module.

## Test/Build Signals

- With `CONFIG_INFINIBAND_ISERT=m`, build output should include `ib_isert.o` and a loadable module.
- With the symbol unset, no iSER target object should be compiled from this directory.
- Any Kbuild syntax issue here would fail early during kernel build descent into the directory.
