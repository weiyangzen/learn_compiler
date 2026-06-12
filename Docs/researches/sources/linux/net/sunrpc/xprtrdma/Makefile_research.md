# Research: sources/linux/net/sunrpc/xprtrdma/Makefile

## Purpose
The `xprtrdma/Makefile` describes how the RPC/RDMA transport module is built. It assembles client-side RPC/RDMA, server-side svc_rdma, FRWR memory registration, RDMA device notification, and optional backchannel support into `rpcrdma.o`.

## Important APIs/data structures
- `obj-$(CONFIG_SUNRPC_XPRT_RDMA) += rpcrdma.o` builds the module when RPC/RDMA transport support is enabled.
- `rpcrdma-y` lists the always-built object files: `transport.o`, `rpc_rdma.o`, `verbs.o`, `frwr_ops.o`, `ib_client.o`, server RDMA files, and `module.o`.
- `rpcrdma-$(CONFIG_SUNRPC_BACKCHANNEL) += backchannel.o` includes reverse-direction RPC/RDMA support only when SunRPC backchannel support is enabled.

## Control flow
- Kbuild evaluates `CONFIG_SUNRPC_XPRT_RDMA`; if enabled, it links `rpcrdma.o`.
- Kbuild then expands `rpcrdma-y` into the core object list and conditionally appends `backchannel.o`.
- `module.o` supplies the module init/exit functions that register the RDMA client, server RDMA, and client transport pieces.

## Dependencies
- Kernel Kbuild syntax and configuration symbols `CONFIG_SUNRPC_XPRT_RDMA` and `CONFIG_SUNRPC_BACKCHANNEL`.
- Object files listed here depend on RDMA core headers, SunRPC client/server transport code, and tracepoint definitions.

## Integration points
- This file is the build-level integration point tying `frwr_ops.c`, `ib_client.c`, `module.c`, and optional `backchannel.c` into the same loadable/built-in transport.
- Server-side svc_rdma and client-side xprtrdma share the same module lifecycle through `module.o`.

## Risks
- If `CONFIG_SUNRPC_BACKCHANNEL` is disabled, symbols from `backchannel.c` must not be referenced by the rest of the linked module.
- Ordering in `rpcrdma-y` generally does not control runtime initialization, but missing `module.o` or `ib_client.o` would break module lifecycle or RDMA device notification.
- Any new source file added to RPC/RDMA must be added to this Makefile or it will not be built.

## Test/build signals
- Build signals are successful compilation with `CONFIG_SUNRPC_XPRT_RDMA=y/m` and with `CONFIG_SUNRPC_BACKCHANNEL` both enabled and disabled.
- Link signals include no unresolved RPC/RDMA symbols in either optional-backchannel configuration.
