# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_app.h

## Purpose
This header defines the NFP application abstraction: app IDs, the app operation table, app container state, and inline dispatch helpers used across the driver.

## Important APIs and Data Structures
- `enum nfp_app_id` names firmware applications.
- `struct nfp_app_type` is the central callback table for lifecycle, vNIC/representor handling, stats, control messages, TC/BPF/XDP, SR-IOV, e-switch, and device lookup.
- `struct nfp_app` stores PF/CPP/PCI backpointers, control vNIC, representor arrays, notifier block, private state, and control MTU.
- Inline wrappers such as `nfp_app_vnic_alloc()`, `nfp_app_setup_tc()`, `nfp_app_ctrl_tx()`, `nfp_app_ctrl_rx()`, and `nfp_app_dev_get()` centralize optional callback checks.

## Control Flow
Most functions are thin guards around app callbacks. Unsupported operations return `0`, `-EINVAL`, or `-EOPNOTSUPP` depending on expected kernel semantics. Control message helpers trace devlink hardware messages before sending to or delivering from the control vNIC.

## Dependencies
It depends on devlink, devlink tracepoints, netdev/BPF/XDP forward declarations, and NFP representor declarations.

## Integration Points
`nfp_app.c` implements non-inline app allocation/start/stop and representor management. `nfp_main.c` stores the selected app in `struct nfp_pf`. `nfp_net_common.c` uses app hooks for netdev ops, TC/BPF/XDP, MTU checks, SR-IOV, and control-vNIC configuration. `nfp_devlink.c` uses e-switch wrappers.

## Risks
The callback table is broad, so app implementations must preserve locking and netdev semantics expected by common code. `nfp_app_ctrl_has_meta()` assumes a non-NULL app. Control tracing uses devlink state and requires valid PF ownership.

## Test and Build Signals
Compile coverage should include app variants under `CONFIG_BPF_SYSCALL`, `CONFIG_NFP_APP_FLOWER`, and `CONFIG_NFP_APP_ABM_NIC`. Runtime signals include correct unsupported-operation errno values, control message tracing, representor open/stop, SR-IOV app callbacks, and e-switch mode get/set behavior.
