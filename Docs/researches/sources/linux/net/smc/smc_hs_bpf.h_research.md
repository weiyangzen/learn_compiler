# Research: sources/linux/net/smc/smc_hs_bpf.h

## Purpose

`smc_hs_bpf.h` declares the internal SMC handshake-control BPF interface. It exposes lookup of registered handshake controllers and provides a configuration-dependent initializer.

## Important APIs/data structures

- `smc_hs_ctrl_find_by_name(const char *name)` returns a registered `struct smc_hs_ctrl` by C-string name.
- `bpf_smc_hs_ctrl_init()` is either implemented by `smc_hs_bpf.c` when `CONFIG_SMC_HS_CTRL_BPF` is enabled or compiled as a no-op inline returning zero.
- `struct smc_hs_ctrl` is provided by `<net/smc.h>`.

## Control flow

The header has no runtime control flow beyond the configuration wrapper. Code can call `bpf_smc_hs_ctrl_init()` unconditionally; BPF support is registered only when configured. Callers of `smc_hs_ctrl_find_by_name()` must already hold `rcu_read_lock()`, as documented in the comment.

## Dependencies

The header includes `<net/smc.h>` for the handshake-control type and flag definitions. It relies on Kconfig through `IS_ENABLED(CONFIG_SMC_HS_CTRL_BPF)`.

## Integration points

- Implemented by `smc_hs_bpf.c`.
- Intended for handshake code that needs to discover named controllers while processing SMC TCP option negotiation.
- Allows module initialization code to be independent of whether BPF handshake control is compiled in.

## Risks

- The RCU locking requirement is documented but not enforced by the type system.
- The no-op initializer makes missing BPF support look like successful initialization; callers must use Kconfig or feature discovery if they need to distinguish support.

## Test/build signals

- Compile with BPF support enabled to validate the external implementation.
- Compile without BPF support to validate the inline stub and avoid unresolved symbols.
- Runtime lookup tests should hold RCU read lock and validate NULL on missing names.
