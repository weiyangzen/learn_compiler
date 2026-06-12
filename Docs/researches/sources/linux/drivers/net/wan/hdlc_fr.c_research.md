# Research: sources/linux/drivers/net/wan/hdlc_fr.c

## Purpose
`hdlc_fr.c` implements Frame Relay protocol support for generic HDLC, including FRAD configuration, PVC child netdevices, normal routed PVCs, bridged Ethernet PVCs, Frame Relay header parsing/building, and LMI link/PVC state management for ANSI, CCITT, Cisco, DTE, DCE, and no-LMI modes.

## Important APIs/data structures
`struct fr_hdr` models the Q.922 two-byte DLCI header with FECN/BECN/DE bits. `struct pvc_device` tracks a DLCI, optional main and Ethernet child netdevices, open count, and PVC state bits such as `new`, `active`, `exist`, `deleted`, `fecn`, `becn`, and Cisco bandwidth. `struct frad_state` stores `fr_proto` settings, the sorted PVC list, DCE PVC count, LMI timer state, reliability state, sequence numbers, and error history. The registered `hdlc_proto` provides close/start/stop/detach/ioctl/netif_rx callbacks.

## Control flow
`fr_ioctl()` configures the FRAD, validates LMI timers and DCE mode, attaches HDLC, and creates/deletes PVC or Ethernet-PVC devices. `fr_start()` either activates all PVCs without LMI or starts the LMI timer. The timer evaluates DTE/DCE reliability and sends LMI enquiries or responses. `fr_lmi_recv()` validates LMI frames, updates sequence/reliability state, sends DCE status reports, and updates DTE PVC existence/active state from full reports. Data transmit from PVC devices builds Frame Relay headers in `pvc_xmit()`, then sends through the FRAD. Receive parses DLCI, diverts LMI frames, resolves PVCs, translates NLPID/SNAP payloads, updates per-PVC stats, and queues to the child device.

## Dependencies
The file depends on the HDLC core, netdevice allocation/registration, Ethernet helpers for bridged PVCs, skb manipulation, timers, copy-to/from-user, rtnetlink type-change notifiers, and Frame Relay ioctl definitions from `<linux/hdlc.h>`.

## Integration points
FRAD netdevices are exposed as `ARPHRD_FRAD`. Child PVC devices are registered as `pvc%d` with `ARPHRD_DLCI` or `pvceth%d` Ethernet devices. The module registers its protocol with `register_hdlc_protocol()` and relies on hardware drivers for HDLC transmit.

## Risks
LMI state handling is intricate: DTE/DCE reliability, full reports, new/deleted PVC state, and sequence counters interact. PVC list updates occur while devices may exist, so teardown ordering and rtnl context matter. Header parsing assumes minimum lengths at each stage; malformed SNAP/LMI frames are counted as errors or drops. DCE full reports can exceed MRU when too many PVCs exist.

## Test/build signals
Useful signals include successful Frame Relay protocol selection, PVC add/delete ioctls, child netdevice registration, LMI timer traffic, carrier state changes on PVCs, and RX/TX stats on PVC devices. Build coverage should include both routed and bridged PVC paths.
