# Research: sources/linux/drivers/net/ethernet/airoha/Makefile

## Purpose
`Makefile` maps the Airoha Kconfig symbols to kernel build objects. It builds the composite Ethernet MAC/PPE module, conditionally adds debugfs support, and builds the standalone NPU object.

## Important APIs/data structures
- `obj-$(CONFIG_NET_AIROHA) += airoha-eth.o` declares the main Ethernet composite object.
- `airoha-eth-y := airoha_eth.o airoha_ppe.o` makes `airoha_eth.c` and `airoha_ppe.c` mandatory parts of `airoha-eth.o`.
- `airoha-eth-$(CONFIG_DEBUG_FS) += airoha_ppe_debugfs.o` adds debugfs support only when debugfs is enabled.
- `obj-$(CONFIG_NET_AIROHA_NPU) += airoha_npu.o` builds the NPU support object independently according to its Kconfig symbol.

## Control flow
- During kbuild evaluation, `CONFIG_NET_AIROHA` controls whether the composite Ethernet object is built in, built as a module, or omitted.
- If the Ethernet object is built, `airoha_eth.o` and `airoha_ppe.o` are always linked into it.
- If `CONFIG_DEBUG_FS` is enabled at the same time, `airoha_ppe_debugfs.o` is also linked into the Ethernet composite.
- `CONFIG_NET_AIROHA_NPU` independently controls whether `airoha_npu.o` is emitted.

## Dependencies
- Consumes symbols declared in the sibling `Kconfig`: `NET_AIROHA` and `NET_AIROHA_NPU`.
- Consumes global `CONFIG_DEBUG_FS` for optional debugfs code.
- Depends on the listed source files existing in the same directory: `airoha_eth.c`, `airoha_ppe.c`, optional `airoha_ppe_debugfs.c`, and `airoha_npu.c`.

## Integration points
- Connects the Kconfig choices to actual object production for the Airoha Ethernet driver directory.
- Links the core Ethernet driver with PPE support in one `airoha-eth` composite.
- Lets debugfs instrumentation become part of the same module/object without changing the main source file.
- Keeps NPU support as its own object controlled by `NET_AIROHA_NPU`.

## Risks
- Because `airoha_eth.o` and `airoha_ppe.o` are always linked together for `NET_AIROHA`, neither part can be built or tested independently through this Makefile.
- Debugfs support changes the composition of `airoha-eth.o`, so unresolved symbol coverage can differ between debugfs and non-debugfs builds.
- `NET_AIROHA` selects `NET_AIROHA_NPU` in Kconfig, but this Makefile still emits separate objects, so module/load ordering must remain compatible with the code's symbol usage.

## Test/build signals
- `CONFIG_NET_AIROHA=y` should produce built-in `airoha-eth.o` containing `airoha_eth.o` and `airoha_ppe.o`.
- `CONFIG_NET_AIROHA=m` should produce the corresponding loadable Ethernet module object.
- `CONFIG_DEBUG_FS=y` should add `airoha_ppe_debugfs.o` to the composite build.
- `CONFIG_NET_AIROHA_NPU=y` or `m` should produce `airoha_npu.o`.
