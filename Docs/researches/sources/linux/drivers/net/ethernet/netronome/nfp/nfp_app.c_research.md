# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_app.c

## Purpose
This file implements the generic NFP application dispatch layer. It maps firmware app IDs to app operation tables and provides common wrappers for netdev init, representor storage, stats, control-message allocation, notifier handling, and app lifecycle.

## Important APIs and Data Structures
- `apps[]` maps `enum nfp_app_id` to `struct nfp_app_type` instances such as NIC, BPF NIC, Flower, and ABM.
- `nfp_app_alloc()` and `nfp_app_free()` allocate the app container.
- `nfp_app_start()` and `nfp_app_stop()` run app-specific lifecycle hooks and register/unregister the netdevice notifier.
- `nfp_app_from_netdev()` resolves either a data vNIC or representor netdev back to its app.
- `nfp_app_reprs_set()` and `nfp_reprs_get_locked()` manage RCU representor arrays.
- Port-stat and control-message helpers dispatch through optional app callbacks.

## Control Flow
Allocation validates that the firmware app ID is supported and that required callbacks exist. Start stores the control vNIC, runs the optional app start callback, then registers a netdevice notifier. The notifier first handles common feature propagation from physical vNICs to representors, then invokes app-specific notifier logic. Stop reverses notifier registration and app-specific state.

## Dependencies
It depends on Linux notifier, RCU, rtnl, SKB allocation, and lockdep helpers. Internal dependencies include `nfp_main.h`, `nfp_net.h`, representor and port support, and firmware MIP naming.

## Integration Points
PF probe creates an app based on firmware app ID, app wrappers are used by common netdev ops, NFDK RX dispatches control and representor traffic through this layer, and devlink e-switch operations call app wrappers from `nfp_app.h`.

## Risks
Callback optionality is intentional but easy to misuse; required app operations are checked only at allocation. Representor arrays are RCU-protected and require correct devlink/rtnl locking. Feature propagation only occurs for NFP netdevs owned by the same app.

## Test and Build Signals
Signals include successful probing for each configured app type, netdev notifier registration, representor feature updates after `NETDEV_FEAT_CHANGE`, control message allocation with metadata headroom, and clean app stop/free paths.
