# Research: sources/linux/net/xfrm/Makefile

## Purpose
`Makefile` maps XFRM Kconfig symbols to the object files that implement the transform subsystem. It builds the core policy/state/hash/input/output/device/NAT keepalive code and optional user, compat, algorithm, interface, IPComp, IP-TFS, statistics, ESP-in-TCP, and BPF helper objects.

## Important APIs/data structures
- `obj-$(CONFIG_XFRM)` collects the core subsystem objects.
- `obj-$(CONFIG_XFRM_ALGO)`, `obj-$(CONFIG_XFRM_USER)`, `obj-$(CONFIG_XFRM_USER_COMPAT)`, `obj-$(CONFIG_XFRM_IPCOMP)`, `obj-$(CONFIG_XFRM_IPTFS)`, and `obj-$(CONFIG_XFRM_ESPINTCP)` gate optional objects.
- `xfrm_interface-*` composes the `xfrm_interface` module from `xfrm_interface_core.o` and, when BTF debug info is enabled, `xfrm_interface_bpf.o`.
- `obj-$(CONFIG_DEBUG_INFO_BTF) += xfrm_state_bpf.o` exposes state BPF helpers when BTF is built.

## Control flow
The kernel build system expands `obj-*` lines according to the selected configuration. If `CONFIG_XFRM_INTERFACE=m`, BTF module debug info controls whether `xfrm_interface_bpf.o` is included in the module; if the interface is built in, regular BTF controls inclusion.

## Dependencies
This file depends on the symbols defined in `sources/linux/net/xfrm/Kconfig` plus BTF debug symbols. It references neighboring XFRM source objects and assumes their module init/exit hooks align with the selected build mode.

## Integration points
The Makefile is the link bridge between configuration and XFRM runtime registration. It determines whether user netlink, compat translation, IPComp transforms, XFRM interfaces, IP-TFS mode callbacks, ESP-in-TCP ULP, and BPF kfunc support are present.

## Risks
Object composition mistakes can create missing symbols, duplicate module content, or absent optional helpers. The BTF conditional split for `xfrm_interface_bpf.o` is subtle because module and built-in interface builds use different debug symbols.

## Test/build signals
Useful build signals are successful allmodconfig-style module builds, built-in `CONFIG_XFRM_INTERFACE=y` with `CONFIG_DEBUG_INFO_BTF=y`, module `CONFIG_XFRM_INTERFACE=m` with `CONFIG_DEBUG_INFO_BTF_MODULES=y`, and targeted builds of `xfrm_algo`, `xfrm_ipcomp`, `xfrm_iptfs`, `xfrm_compat`, and `espintcp`.
