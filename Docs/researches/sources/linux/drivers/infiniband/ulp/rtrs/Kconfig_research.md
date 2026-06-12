# Research: sources/linux/drivers/infiniband/ulp/rtrs/Kconfig

## Purpose

`rtrs/Kconfig` defines the RDMA Transport (RTRS) core, client, and server configuration symbols. It lets kernel builds include RTRS as a reliable RDMA transport layer with multipathing support for storage-style users such as RNBD.

## Important APIs/Data Structures

- `config INFINIBAND_RTRS` is a hidden tristate core symbol depending on `INFINIBAND_ADDR_TRANS`.
- `config INFINIBAND_RTRS_CLIENT` is the user-visible client module option; it depends on RDMA address translation and selects the core.
- `config INFINIBAND_RTRS_SERVER` is the user-visible server module option; it also depends on RDMA address translation and selects the core.
- Help text documents client multipathing and server IO request processing roles.

## Control Flow

This file has no runtime control flow. During configuration, selecting the client or server enables the hidden core symbol. Kbuild then uses the symbols in `rtrs/Makefile` to decide which composite objects to compile.

## Dependencies

All RTRS symbols depend on `INFINIBAND_ADDR_TRANS`, matching the RDMA CM/address translation requirements of the transport. Client and server symbols depend on the core symbol by `select`.

## Integration Points

- `rtrs/Makefile` maps the symbols to `rtrs-core.o`, `rtrs-client.o`, and `rtrs-server.o`.
- Client files in this work item (`rtrs-clt-stats.c`, `rtrs-clt-sysfs.c`, and trace files) are included only when `CONFIG_INFINIBAND_RTRS_CLIENT` is enabled.
- Server support is configured in the same file but implemented by source files outside this work item.

## Risks

- `select INFINIBAND_RTRS` means client/server enable the core without asking the user; the core dependency must remain sufficient for shared code.
- Help text is broad and does not name all downstream consumers, so users may need external documentation to understand why they need RTRS.
- Splitting client and server modules requires Makefile consistency so selected symbols build the expected object sets.

## Test/Build Signals

- Enabling only the client should build `rtrs-core.o` and `rtrs-client.o`.
- Enabling only the server should build `rtrs-core.o` and `rtrs-server.o`.
- With RDMA address translation unavailable, all RTRS options should be unavailable.
