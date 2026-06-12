# Research: sources/linux/net/smc/smc_netlink.h

## Purpose

`smc_netlink.h` declares shared generic netlink state and helpers for SMC dump handlers. It provides access to the registered family, UEID policy, and a small dump context stored in `netlink_callback`.

## Important APIs/data structures

- `extern struct genl_family smc_gen_nl_family` is used by dump handlers to emit messages.
- `extern const struct nla_policy smc_gen_ueid_policy[]` is shared with handlers that parse UEID attributes.
- `struct smc_nl_dmp_ctx` stores up to three integer positions for paginated dumps.
- `smc_nl_dmp_ctx()` casts `netlink_callback->ctx` to the SMC context type.
- `smc_nl_init()` and `smc_nl_exit()` declare family lifecycle.

## Control flow

The header has no major runtime flow. Dump handlers call `smc_nl_dmp_ctx(cb)` to persist list iteration positions across multipart netlink dumps. Initialization and exit are implemented in `smc_netlink.c`.

## Dependencies

It includes `<net/netlink.h>` and `<net/genetlink.h>`.

## Integration points

- Included by `smc_core.c`, `smc_ib.c`, `smc_ism.c`, and `smc_netlink.c`.
- The dump context layout is shared by all SMC generic netlink dump implementations.
- The family object is used with `genlmsg_put()` in multiple source files.

## Risks

- `netlink_callback->ctx` must be large enough for `struct smc_nl_dmp_ctx`; generic netlink dump infrastructure normally provides this, but the cast has no compile-time type safety.
- Position array indexes are convention-based per dump handler; inconsistent use can break pagination.

## Test/build signals

- Compile all netlink dump users to ensure the shared family and context declarations resolve.
- Runtime pagination tests should dump lists larger than one skb and confirm positions resume correctly.
