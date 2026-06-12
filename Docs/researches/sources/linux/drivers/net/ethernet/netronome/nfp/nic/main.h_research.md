# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nic/main.h

## Purpose
This header defines NIC-app private state, especially optional DCB state, and declares the DCB lifecycle hooks used by `nic/main.c`.

## Important APIs/Data Structures
When `CONFIG_DCB` is enabled it defines DCB constants and `struct nfp_dcb`, containing DSCP/PCP/TC mappings, rate/TSA state, trust status, mapped CPP area, mapped table pointer, and per-vNIC config offset. It declares `nfp_nic_dcb_init()` and `nfp_nic_dcb_clean()`, with inline no-op fallbacks when DCB is disabled. `struct nfp_app_nic_private` embeds `struct nfp_dcb` under `CONFIG_DCB`.

## Control Flow
There is no executable flow besides inline no-op fallbacks. Main app code allocates `struct nfp_app_nic_private` and calls the declared lifecycle functions.

## Dependencies
It includes Linux netdevice declarations and relies on DCB constants such as `IEEE_8021QAZ_MAX_TCS` when `CONFIG_DCB` is set. It references `struct nfp_net` and `struct nfp_cpp_area` through included context.

## Integration Points
The header links NIC app lifecycle to DCB implementation and ensures the NIC app has per-vNIC storage only when DCB state is compiled in.

## Risks
Conditional structure size changes affect `nic/main.c` allocation behavior. Any code assuming `app_priv` exists must consider the `CONFIG_DCB` disabled case, where `sizeof(struct nfp_app_nic_private)` can be zero.

## Test/Build Signals
Build with and without `CONFIG_DCB` should both succeed. With DCB disabled, the inline init returns 0 and clean is a no-op; with DCB enabled, symbols from `dcb.c` must link.
