# Research: sources/linux/net/smc/Makefile

## Purpose
This Makefile defines how the SMC protocol family is built. It assembles the main `smc.o` composite object, optional diagnostic object, sysctl support, and optional handshake BPF support.

## Important APIs/Data Structures
Build directives include `ccflags-y += -I$(src)`, `obj-$(CONFIG_SMC) += smc.o`, `obj-$(CONFIG_SMC_DIAG) += smc_diag.o`, and the `smc-y` component list. Main components include AF_SMC sockets, PNET, InfiniBand, CLC, core, work requests, LLC, CDC, TX/RX, close handling, ISM, netlink, stats, tracepoints, and inet integration.

## Control Flow
Kbuild includes `smc.o` when `CONFIG_SMC` is enabled and links all `smc-y` members into that composite. It conditionally adds `smc_sysctl.o` when `CONFIG_SYSCTL` is enabled and `smc_hs_bpf.o` when `CONFIG_SMC_HS_CTRL_BPF` is enabled. `smc_diag.o` is built separately under `CONFIG_SMC_DIAG`.

## Dependencies
The Makefile depends on Kconfig symbols from `net/smc/Kconfig`, source-local includes via `-I$(src)`, and the existence of all listed SMC implementation files.

## Integration Points
The resulting objects integrate SMC into the networking stack as either built-in or module code depending on `CONFIG_SMC`. The diagnostic object supports socket monitoring tooling, while optional sysctl and BPF objects add runtime configuration and handshake control.

## Risks
Component ordering in `smc-y` can matter for link dependencies and initialization references. Missing conditional guards would either omit features under valid configs or reference unavailable objects. The local include path can hide include-order assumptions inside SMC sources.

## Test/Build Signals
Build matrix coverage should include `CONFIG_SMC=y/m`, `CONFIG_SMC_DIAG=y/m`, `CONFIG_SYSCTL` on/off, and `CONFIG_SMC_HS_CTRL_BPF` on/off with BPF dependencies satisfied.
