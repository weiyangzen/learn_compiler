# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-debugfs.h

## Purpose
This header declares the DPAA2 Ethernet debugfs state and helper entry points, with no-op stubs when debugfs is disabled.

## Important APIs/Data Structures
- `struct dpaa2_debugfs` stores the per-interface debugfs directory dentry.
- `dpaa2_eth_dbg_init()` and `dpaa2_eth_dbg_exit()` manage the global DPAA2 Ethernet debugfs root.
- `dpaa2_dbg_add()` and `dpaa2_dbg_remove()` manage per-netdev debugfs files.
- `CONFIG_DEBUG_FS` selects real declarations versus inline empty stubs.

## Control Flow
The header itself has no runtime flow. Compile-time conditionals decide whether callers link to real debugfs functions from `dpaa2-eth-debugfs.c` or inline no-op helpers.

## Dependencies
It depends on `linux/dcache.h` for `struct dentry` and forward-declares `struct dpaa2_eth_priv`.

## Integration Points
`struct dpaa2_eth_priv` embeds `struct dpaa2_debugfs` through the main DPAA2 header. The main driver can call debugfs helpers unconditionally because this header supplies stubs when `CONFIG_DEBUG_FS` is off.

## Risks
- The per-interface dentry lifetime must match netdev/private-state lifetime in the implementation.
- Callers must include this header rather than manually guarding all debugfs calls, or disabled-debugfs builds may fail.

## Test/Build Signals
Build signals are successful DPAA2 Ethernet compilation with `CONFIG_DEBUG_FS=y` and `CONFIG_DEBUG_FS=n`. Runtime signal with debugfs enabled is a populated `dpaa2-eth` debugfs tree.
