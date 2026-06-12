# Research: sources/linux/drivers/soc/qcom/pmic_glink_altmode.c

## Purpose
This auxiliary driver implements PMIC GLINK USB-C altmode handling. It subscribes to PMIC GLINK owner messages, enables altmode notifications, parses Type-C/DisplayPort/Thunderbolt/USB4 notifications, controls orientation switches, muxes, retimers, and emits DP HPD bridge notifications.

## Important APIs/data structures
The driver registers an auxiliary driver named `pmic_glink_altmode`. It uses PMIC GLINK client APIs rather than exporting its own public symbols. Key message structs are `usbc_write_req`, `usbc_notify`, `usbc_sc8180x_notify`, `usbc_sc8280x_dp_data`, and `usbc_sc8280x_tbt_data`. `struct pmic_glink_altmode` owns the PMIC GLINK client, owner ID, ack completion, request mutex, enable work, and up to three ports. `struct pmic_glink_altmode_port` stores Type-C switch/mux/retimer handles, DP/TBT altmode descriptors, HPD bridge, current notification state, and a worker.

## Control flow
Probe chooses the PMIC GLINK owner ID, initializes ack/request state, walks child connector nodes by `reg`, allocates a DP HPD bridge per valid port, acquires Type-C mux, retimer, and orientation switch handles, then registers a PMIC GLINK client. When PMIC GLINK reports the service up, enable work sends `ALTMODE_PAN_EN`.

Incoming messages complete pending write-request acks or parse notification formats. SC8180x uses a packed 32-bit notification; newer formats use `usbc_notify` plus SVID in the opcode high bits. Parsed state is stored in the port and the port worker applies the switch/mux/retimer state: DP, TBT, USB4, USB-only, or safe mode. DP notifications also call `drm_aux_hpd_bridge_notify()`. After handling a port notification, the worker sends `ALTMODE_PAN_ACK` for that port.

## Dependencies
The file depends on the PMIC GLINK core, PDR state constants, auxiliary bus, OF/fwnode child nodes, DRM DP AUX HPD bridge helpers, USB PD Type-C altmode definitions, Type-C mux/retimer/switch APIs, completions, mutexes, and workqueues.

## Integration points
The parent `pmic_glink.c` creates the `pmic_glink.altmode` auxiliary device. Connector child nodes must provide `reg` and Type-C switch/mux/retimer firmware references. The quirk table maps `qcom,sc8180x-pmic-glink` parents to the legacy `PMIC_GLINK_OWNER_USBC`; otherwise the driver uses `PMIC_GLINK_OWNER_USBC_PAN`.

## Risks
The write request ack has no request identifier, so the driver serializes requests with a mutex and one completion; lost or out-of-order acks cause timeouts. Notification lengths are strict and malformed messages are dropped. DP pin assignment maps by subtracting `DPAM_HPD_A`, so unexpected assignment values can produce invalid modes. Work items can run after state changes unless device-managed teardown and work lifetime remain balanced. Type-C callbacks and PMIC GLINK request sends can fail independently after state has already been parsed.

## Test/build signals
Build coverage should include PMIC GLINK, auxiliary bus, DRM AUX bridge, and USB Type-C mux/retimer support. Runtime signals include successful acquisition of per-port mux/retimer/switch handles, successful `ALTMODE_PAN_EN` ack when the PMIC GLINK service comes up, correct mux state transitions for DP/TBT/USB4/USB/safe notifications, and DP HPD notifications reaching the bridge.
