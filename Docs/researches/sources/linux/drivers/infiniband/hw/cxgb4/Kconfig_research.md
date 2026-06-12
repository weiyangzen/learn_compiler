# Research: sources/linux/drivers/infiniband/hw/cxgb4/Kconfig

## Purpose
This Kconfig entry defines `CONFIG_INFINIBAND_CXGB4`, the Chelsio T4/T5 iWARP/RDMA driver option. It controls whether the Chelsio RDMA provider is disabled, built into the kernel, or built as the `iw_cxgb4` module.

## Important APIs/Data Structures
- `config INFINIBAND_CXGB4` is a `tristate` option labeled "Chelsio T4/T5 RDMA Driver".
- `depends on CHELSIO_T4 && INET` requires the Chelsio Ethernet driver stack and IPv4/INET support.
- `depends on INFINIBAND_ADDR_TRANS` requires RDMA address translation support.
- `select CHELSIO_LIB` and `select GENERIC_ALLOCATOR` pull in helper library and generic allocation infrastructure needed by the driver.

## Control Flow
There is no runtime control flow in this file. Its build-time control flow is Kconfig dependency resolution: the option is visible only when the Chelsio network driver, INET, and RDMA address translation are available, and enabling it selects the support libraries it needs.

## Dependencies
- Chelsio Ethernet support via `CHELSIO_T4`.
- Networking address support via `INET`.
- RDMA address translation via `INFINIBAND_ADDR_TRANS`.
- Selected helpers `CHELSIO_LIB` and `GENERIC_ALLOCATOR`.

## Integration Points
- `drivers/infiniband/hw/cxgb4/Makefile` consumes `CONFIG_INFINIBAND_CXGB4` to build `iw_cxgb4.o`.
- The option integrates the Chelsio network hardware stack with the kernel RDMA subsystem as an iWARP provider.
- The help text documents module naming, so packaging and modprobe flows should expect `iw_cxgb4`.

## Risks
- Missing or mismatched Chelsio Ethernet support prevents the RDMA driver from being offered or built.
- Dependency changes can make the option visible in invalid configurations or hide it from valid Chelsio RDMA builds.
- Because this is a hardware provider, compile coverage alone does not prove that address translation and Chelsio lower-layer integration work at runtime.

## Test/Build Signals
- Kconfig tests should verify the option is visible with `CHELSIO_T4`, `INET`, and `INFINIBAND_ADDR_TRANS` enabled.
- Build coverage should include `CONFIG_INFINIBAND_CXGB4=m` to confirm the `iw_cxgb4` module path and `CONFIG_INFINIBAND_CXGB4=y` for built-in integration.
- Dependency coverage should confirm that `CHELSIO_LIB` and `GENERIC_ALLOCATOR` are selected when the driver is enabled.
