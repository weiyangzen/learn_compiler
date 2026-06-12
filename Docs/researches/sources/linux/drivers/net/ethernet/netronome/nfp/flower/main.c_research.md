# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/main.c

## Purpose
`flower/main.c` is the application glue for the NFP Flower NIC mode. It registers the `app_flower` application type, initializes Flower private state and firmware feature negotiation, creates physical/PF/VF representors, maps firmware port IDs to netdevs, handles representor lifecycle operations, starts tunnel/indirect TC integration, and routes netdev events to Flower subsystems.

## Important APIs/data structures
The file defines `const struct nfp_app_type app_flower`, whose callbacks cover init/clean, vNIC allocation/init/clean, representor open/stop/preclean/clean/MTU change, start/stop, netdev events, control-message RX, SR-IOV enable/disable, eswitch mode, dev lookup, and TC setup.

Internal port IDs are managed by an IDR in `priv->internal_ports` for offloadable non-representor devices such as OVS/tunnel devices. Non-representor private references are tracked in `priv->non_repr_priv`.

Representor helpers create physical, PF, and VF representors, allocate NFP ports, assign firmware port IDs using CMSG helpers, send reify messages, wait for firmware acknowledgements, and send the MAC representor inventory.

## Control flow
Initialization validates required PF resources (`eth_tbl`, MAC stats BAR, VF config BAR), reads and validates `hw_flower_version`, reads host context memory/count symbols with fallbacks, allocates `nfp_flower_priv`, initializes CMSG queues/work, reify and MTU wait queues, metadata, extra feature bits, and then synchronizes host-supported feature bits with firmware. If firmware accepts LAG or flow merge enable symbols, it initializes those subsystems; QoS initializes when VF rate-limit features are present.

vNIC init stores `priv->nn`, creates physical representors, creates one PF representor, and creates VF representors if SR-IOV VFs exist. Representor creation sends `PORT_REIFY` messages and waits for replies before continuing. Physical representor creation also sends `MAC_REPR` after representors are registered so firmware responses can be resolved.

Start optionally sends a LAG reset, registers the indirect TC callback, and starts tunnel configuration. Stop reverses tunnel config and indirect TC registration. Clean purges queued CMSGs, flushes work, cleans QoS/LAG/internal ports/metadata, and frees private state.

MTU changes for physical representors send a port-mod MTU-only message and wait for a firmware ack tracked in `app_priv->mtu_conf`. Netdev events flow through LAG handling, internal-port unregister cleanup, and tunnel MAC event handling.

## Dependencies
This file depends on NFP app framework, representor and port helpers, firmware runtime symbols, NSP/CPP data, devlink eswitch mode, Flower metadata, CMSG helpers, tunnel config, LAG, QoS, TC setup, and kernel flow indirect-device registration.

## Integration points
The NFP app core discovers `app_flower` and calls its callbacks. Firmware control messages enter through `nfp_flower_cmsg_rx()`. TC offload enters through `nfp_flower_setup_tc()` and indirect callbacks. Representor netdev operations use portmod/reify CMSG helpers, while firmware port IDs are resolved through `nfp_flower_dev_get()`.

## Risks
Feature negotiation depends on runtime symbols; missing symbols can disable features silently or with warnings. Representor reify waits have a short timeout and can fail startup if firmware does not reply. Cleanup order matters because firmware may send messages during representor registration and teardown. Internal port IDs are limited to 1..255 and must be freed on unregister. MTU changes can fail if firmware lacks NBI MTU support or does not ack.

## Test/build signals
Build coverage requires Flower app support and all referenced subsystems. Runtime signals include unsupported firmware version/resource warnings, host feature ACK timeout, LAG/merge enable warnings, representor reify timeout, MTU ack timeout, representor creation logs, tunnel config start/stop success, and correct SR-IOV VF representor creation/removal.
