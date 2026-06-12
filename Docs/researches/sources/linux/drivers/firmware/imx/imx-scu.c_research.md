# Research: sources/linux/drivers/firmware/imx/imx-scu.c

## Purpose
Provides the legacy i.MX System Controller Unit IPC core over mailbox channels and exports a synchronous RPC call API.

## Important APIs/data structures
`imx_sc_ipc` stores eight MU channels, lock, completions, current message, and fast-IPC mode. `imx_sc_chan` wraps mailbox client/channel state. Exports `imx_scu_get_handle()` and `imx_scu_call_rpc()`.

## Control flow
RPC callers lock the IPC, set up response state, send message words sequentially through mailbox channels, wait for completion when a response is expected, translate SCU status to Linux errno, and unlock. RX callbacks collect words across channels or copy full fast-IPC messages, then complete waiters.

## Dependencies
Uses Linux mailbox client APIs, platform/OF probing, completions, mutexes, SCU firmware RPC message definitions, and child platform population.

## Integration points
Core dependency for `misc.c`, `rm.c`, `imx-scu-irq.c`, and `imx-scu-soc.c`. It exposes a global SCU IPC handle for client drivers.

## Risks
Ordering across independent mailbox channels is enforced by waiting for `tx_done`; changing that can break SCU word ordering. Timeouts leave firmware/client state uncertain. Only one global handle is supported.

## Test/build signals
Built with `CONFIG_IMX_SCU`. Runtime tests should verify mailbox probe, RPC success/error mapping, timeout behavior, and child platform device creation.
