# Research: sources/linux/include/net/netfilter/nf_hooks_lwtunnel.h

## Purpose
Declares the sysctl handler that controls lightweight-tunnel netfilter hook behavior when sysctl support is enabled.

## Important APIs/Data Structures
`nf_hooks_lwtunnel_sysctl_handler()` accepts a `ctl_table`, write flag, user buffer, length pointer, and file offset pointer, matching the standard sysctl handler shape.

## Control Flow
There is no runtime implementation in this header. When `CONFIG_SYSCTL` is set, sysctl registration code can route reads and writes through this handler; otherwise no declaration is exposed.

## Dependencies
Depends on `linux/sysctl.h`, `linux/types.h`, and the `CONFIG_SYSCTL` build option.

## Integration Points
Integrates with the netfilter per-net sysctl tree and the lwtunnel-specific sysctl directory tracked by netfilter namespace state.

## Risks
Callers must guard use with `CONFIG_SYSCTL`; otherwise the symbol is not declared. Handler behavior likely affects packet hook enablement for encapsulated routes, so incorrect sysctl validation can affect forwarding policy.

## Test/Build Signals
Build coverage is the primary signal: configurations with sysctl and lwtunnel netfilter should resolve the handler, while non-sysctl builds should not reference it.
