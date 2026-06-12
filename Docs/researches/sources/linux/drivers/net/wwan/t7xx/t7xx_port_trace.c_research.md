# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_port_trace.c

## Purpose
This file implements the optional debugfs relay-backed trace port for t7xx modem logs. It creates a relay channel under the WWAN debugfs directory when the modem is ready and writes received trace SKBs into that relay buffer.

## Important APIs/data structures
The exported operations object is `t7xx_trace_port_ops`. Relay callbacks create/remove debugfs files and decide whether a new subbuffer can start. Constants set the trace subbuffer size and subbuffer count. The trace state is stored in `port->log.relaych` and `t7xx_dev->debugfs_dir`.

## Control flow
On modem ready, `t7xx_port_trace_md_state_notify` obtains the WWAN debugfs directory, creates a module-specific subdirectory, opens a relay channel, and stores it in the port. Received SKBs are written to the relay channel and freed. Uninit closes the relay channel, removes debugfs recursively, and clears the pointer.

## Dependencies
It depends on `CONFIG_WWAN_DEBUGFS` use through the port table, Linux debugfs, relayfs, SKB, WWAN debugfs helpers, and t7xx port/proxy/state definitions.

## Integration points
`t7xx_port_proxy.c` includes this operation for the MD log port when debugfs is enabled. PCI sysfs debug-port toggling can initialize or uninitialize debug-only ports.

## Risks
Relay buffer full conditions drop traces and rate-limit errors. Debugfs directory ownership spans WWAN core and t7xx state; reference handling via `wwan_get_debugfs_dir`/`wwan_put_debugfs_dir` must remain balanced. Receive returns `-EINVAL` if relay is not ready.

## Test/build signals
Build with `CONFIG_WWAN_DEBUGFS` should expose the trace operations. Runtime signals include debugfs directory creation on modem ready, `relay_ch` file availability, trace data appearing under load, and clean removal on uninit or debug-port disable.
