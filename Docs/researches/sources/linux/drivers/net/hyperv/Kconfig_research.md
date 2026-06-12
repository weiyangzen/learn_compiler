# Research: sources/linux/drivers/net/hyperv/Kconfig

## Purpose
This Kconfig fragment declares the build-time option for the Microsoft Hyper-V virtual network driver. It exposes `CONFIG_HYPERV_NET` as a tristate driver option and ties it to the Hyper-V VMBus transport.

## Important APIs/data structures
- `config HYPERV_NET` is the only symbol defined here.
- The symbol is `tristate`, so the driver can be built in, built as a module, or disabled.
- `depends on HYPERV_VMBUS` requires the Hyper-V bus infrastructure before the network driver can be selected.
- `select UCS2_STRING` and `select NLS` pull in string/NLS helpers needed by the driver stack.

## Control flow
Kconfig evaluation makes `HYPERV_NET` visible only when `HYPERV_VMBUS` is available. Selecting the option enables the Makefile entry that builds the `hv_netvsc` composite object from its component files.

## Dependencies
The direct dependency is `HYPERV_VMBUS`. The direct selected symbols are `UCS2_STRING` and `NLS`. The file does not define lower-level C dependencies itself; those are expressed by the source files and headers compiled under the `hv_netvsc` object.

## Integration points
This symbol integrates with `drivers/net/hyperv/Makefile` through `obj-$(CONFIG_HYPERV_NET) += hv_netvsc.o`. It is the user-facing configuration gate for the Hyper-V network device driver and therefore controls compilation of the netvsc core, RNDIS filter, trace support, driver front end, and BPF/XDP integration.

## Risks
Because `select` forces dependencies on behalf of the user, any future change that requires additional helper libraries must be reflected here or compilation may fail under minimal Hyper-V configurations. The broad help text does not describe optional features such as XDP, SR-IOV/VF cooperation, or RSS; users must infer those from runtime support and related kernel options.

## Test/build signals
Build validation is primarily configuration matrix coverage: `CONFIG_HYPERV_NET=y`, `m`, and unset, each with `HYPERV_VMBUS` availability checked. The expected Makefile result is that `hv_netvsc.o` is compiled only when this symbol is enabled. Runtime smoke signals are the presence of the Hyper-V virtual network driver on VMBus systems and absence of unresolved selected-symbol dependencies in minimal builds.
