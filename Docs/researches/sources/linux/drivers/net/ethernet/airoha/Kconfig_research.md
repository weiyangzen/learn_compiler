# Research: sources/linux/drivers/net/ethernet/airoha/Kconfig

## Purpose
`Kconfig` declares the configuration surface for Airoha Ethernet support. It introduces the vendor gate and three feature symbols: the NPU support driver, the SoC Gigabit Ethernet driver, and optional flow-stat counters.

## Important APIs/data structures
- `config NET_VENDOR_AIROHA` is the vendor-level boolean menu entry. It depends on `ARCH_AIROHA || COMPILE_TEST`.
- `config NET_AIROHA_NPU` is a tristate for Airoha Network Processor support and selects `WANT_DEV_COREDUMP` and `REGMAP_MMIO`.
- `config NET_AIROHA` is a tristate for Airoha SoC Gigabit Ethernet MAC support. It depends on `NET_DSA || !NET_DSA`, selects `NET_AIROHA_NPU`, and selects `PAGE_POOL`.
- `config NET_AIROHA_FLOW_STATS` is a boolean defaulting to `y` when available and depends on both `NET_AIROHA` and `NET_AIROHA_NPU`.

## Control flow
- The vendor option appears only when the architecture is Airoha or compile-test coverage is requested.
- If `NET_VENDOR_AIROHA` is disabled, the nested Airoha NPU, Ethernet, and flow-stat options are not offered.
- Enabling `NET_AIROHA` also enables the NPU support dependency and page-pool infrastructure selection.
- `NET_AIROHA_FLOW_STATS` defaults on, but only in configurations where both Ethernet and NPU support are enabled.

## Dependencies
- Depends on kernel Kconfig symbols `ARCH_AIROHA`, `COMPILE_TEST`, `NET_DSA`, `WANT_DEV_COREDUMP`, `REGMAP_MMIO`, and `PAGE_POOL`.
- The selected symbols correspond to objects built by the sibling `Makefile`: `NET_AIROHA` builds `airoha-eth.o`, and `NET_AIROHA_NPU` builds `airoha_npu.o`.
- `NET_AIROHA_FLOW_STATS` is a configuration dependency for flow-table statistics, with implementation expected in the Airoha driver set.

## Integration points
- Integrates the Airoha Ethernet directory into the kernel networking device configuration menu.
- Provides the symbols consumed by `sources/linux/drivers/net/ethernet/airoha/Makefile`.
- Ensures the Ethernet MAC driver has NPU and page-pool support available when selected.
- Allows compile-test builds outside native Airoha SoCs through `COMPILE_TEST`.

## Risks
- `depends on NET_DSA || !NET_DSA` is tautological and effectively documents compatibility with either DSA state rather than constraining selection.
- `NET_AIROHA` selects `NET_AIROHA_NPU`, so configurations cannot build the Ethernet MAC without the NPU object.
- `NET_AIROHA_FLOW_STATS` defaults to enabled, which may expose untested statistic paths whenever the base drivers are selected.
- The vendor gate prevents discovery of these options unless `NET_VENDOR_AIROHA` is enabled.

## Test/build signals
- Menuconfig visibility should show the vendor entry under Airoha or compile-test configurations.
- `CONFIG_NET_AIROHA=m` should cause the Makefile to build the composite `airoha-eth.o` and also select/build NPU support.
- `CONFIG_NET_AIROHA_NPU=m` should build `airoha_npu.o`.
- `CONFIG_NET_AIROHA_FLOW_STATS=y` should be available only when both base Airoha Ethernet and NPU symbols are enabled.
