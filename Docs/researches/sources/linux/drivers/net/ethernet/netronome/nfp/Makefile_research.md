# Research: sources/linux/drivers/net/ethernet/netronome/nfp/Makefile

## Purpose
This Makefile assembles the Netronome NFP driver module/object. It lists the common core, datapath, app, representor, devlink, NIC, and optional offload objects that form `nfp.o`.

## Important APIs/Data Structures
The main kbuild variables are `obj-$(CONFIG_NFP) += nfp.o`, `nfp-objs := ...`, and feature-specific additions through `ifeq` blocks and `nfp-$(CONFIG_...) += ...`. The common object list includes `nfpcore`, NFD datapath variants, `nfp_app`, devlink, netdev, representor, SR-IOV, port, shared buffer, and NIC app objects.

## Control Flow
Build control flow starts by creating `nfp.o` when `CONFIG_NFP` is set. It always includes the core driver objects, then conditionally appends TLS crypto support when `CONFIG_TLS_DEVICE=y`, Flower app objects when `CONFIG_NFP_APP_FLOWER=y`, BPF offload objects when `CONFIG_BPF_SYSCALL=y`, ABM app objects when `CONFIG_NFP_APP_ABM_NIC=y`, IPsec objects through `CONFIG_NFP_NET_IPSEC`, debugfs through `CONFIG_NFP_DEBUG`, and DCB support through `CONFIG_DCB`.

## Dependencies
The Makefile depends on Kconfig symbols from `netronome/Kconfig` and broader networking symbols such as `CONFIG_TLS_DEVICE`, `CONFIG_BPF_SYSCALL`, and `CONFIG_DCB`. It also assumes the listed source subdirectories are present in the NFP subtree.

## Integration Points
This is the build integration point for ABM files in this work item: `abm/cls.o`, `abm/ctrl.o`, `abm/qdisc.o`, and `abm/main.o` are linked into `nfp.o` only with `CONFIG_NFP_APP_ABM_NIC=y`. It also connects optional offload implementations to the single NFP module rather than producing separate modules.

## Risks
Feature code is statically linked into `nfp.o` based on build-time symbols, so missing conditional guards can create unresolved references when a dependency is disabled. The object list is broad and ordering can matter for built-in initialization references. `CONFIG_TLS_DEVICE` is checked directly with `ifeq`, so only built-in TLS device support triggers `crypto/tls.o` in this file.

## Test/Build Signals
Build signals include `nfp.o` containing the expected common objects under `CONFIG_NFP`, Flower objects appearing with `CONFIG_NFP_APP_FLOWER`, ABM objects appearing with `CONFIG_NFP_APP_ABM_NIC`, and no unresolved symbols when optional symbols are toggled. A useful check is inspecting the generated module object or kbuild command line for `abm/cls.o`, `abm/ctrl.o`, `abm/qdisc.o`, and `abm/main.o`.
