# Research: sources/linux/drivers/net/usb/qmi_wwan.c

## Purpose

This file implements the Linux USB network driver for Qualcomm MSM Interface (QMI) WWAN modems. It binds supported USB modem interfaces through `usbnet`, exposes the QMI control channel through the `cdc-wdm` subdriver, handles Ethernet-vs-raw-IP packet fixups, supports QMAP/QMI mux child network devices, and carries a large USB device-id table for vendor-specific modem layouts.

## Important APIs/Data Structures

- `struct qmi_wwan_state` is stored in `usbnet->data` and tracks the `cdc-wdm` subdriver, power-management reference count, mode flags, and the selected control/data USB interfaces.
- `enum qmi_wwan_flags` records runtime modes: `QMI_WWAN_FLAG_RAWIP`, `QMI_WWAN_FLAG_MUX`, and `QMI_WWAN_FLAG_PASS_THROUGH`.
- `enum qmi_wwan_quirks` currently defines `QMI_WWAN_QUIRK_DTR` for devices that need CDC DTR asserted.
- `struct qmimux_hdr` describes the QMAP framing header with padding, mux id, and packet length fields.
- `struct qmimux_priv` stores each mux child netdev's parent `real_dev` and `mux_id`.
- `qmi_wwan_netdev_ops` wires the parent netdev into `usbnet_open`, `usbnet_stop`, `usbnet_start_xmit`, `usbnet_tx_timeout`, `usbnet_change_mtu`, and the driver's guarded MAC-address setter.
- `qmimux_netdev_ops` wires mux child devices into `qmimux_open`, `qmimux_stop`, and `qmimux_start_xmit`.
- Sysfs groups expose parent `qmi` attributes (`raw_ip`, `add_mux`, `del_mux`, `pass_through`) and mux-child `qmap/mux_id`.
- `qmi_wwan_info` and `qmi_wwan_info_quirk_dtr` are the `usbnet` `driver_info` profiles used by the USB id table.

## Control Flow

- Probe enters `qmi_wwan_probe()`. Dynamic IDs without `driver_info` are assigned the default profile, interface-number matches are rejected unless the interface class is vendor-specific, a Quectel EC20 layout quirk can skip interface 0, two-endpoint diagnostic interfaces are rejected, and valid candidates pass to `usbnet_probe()`.
- `usbnet_probe()` calls `qmi_wwan_bind()`. Bind initializes `qmi_wwan_state`, parses CDC descriptors, discovers separate control/data interfaces from a CDC Union descriptor when present, applies CDC Ethernet MTU/MAC information, claims a separate data interface, registers the `cdc-wdm` QMI subdriver, applies DTR wake quirks, sanitizes unusable modem MAC addresses, and installs netdev ops plus sysfs attributes.
- `qmi_wwan_register_subdriver()` collects usbnet endpoints, chooses the control interrupt endpoint, registers `cdc-wdm` with `usb_cdc_wdm_register()`, and clears `dev->status` so usbnet does not consume the same endpoint.
- Receive packets flow through `qmi_wwan_rx_fixup()`. It delegates to QMAP mux parsing when mux mode is enabled, marks pass-through traffic as `ETH_P_MAP`, accepts raw IPv4/IPv6 packets in raw-IP mode, or synthesizes/fixes Ethernet headers for firmware that sometimes emits raw IP on an Ethernet-like function.
- QMAP receive handling in `qmimux_rx_fixup()` walks concatenated `qmimux_hdr` frames, validates lengths and padding, finds the upper mux netdev by mux id, allocates a new skb, classifies IPv4/IPv6, and delivers it through `netif_rx()`.
- QMAP transmit handling in `qmimux_start_xmit()` prepends a `qmimux_hdr`, rewrites `skb->dev` to the parent usbnet device, sends through `dev_queue_xmit()`, and updates software TX stats or drops.
- Sysfs writes to `raw_ip` change the parent netdev type under RTNL only while the device is stopped and after `NETDEV_PRE_TYPE_CHANGE` notifiers approve. Writes to `add_mux` and `del_mux` create or remove stacked mux netdevs under RTNL. Writes to `pass_through` only succeed once raw-IP mode is active.
- Suspend and resume wrappers call usbnet first/last and then the `cdc-wdm` subdriver on the control interface, with rollback if either side fails.
- Disconnect tears down mux upper devices if present, then calls `usbnet_disconnect()`. Unbind disconnects the subdriver, clears DTR/power state for USB3-style DTR quirks, releases any separately claimed interface, and clears state pointers.

## Dependencies

- USB networking core: `usbnet_probe`, `usbnet_disconnect`, endpoint discovery, MTU changes, netdev open/stop/xmit/timeout helpers, command writes, suspend/resume, and `struct driver_info`.
- USB and CDC helpers: USB descriptors, interface claiming/releasing, CDC descriptor parsing, CDC control-line-state requests, autosuspend hooks, and the `cdc-wdm` control-channel registration API.
- Network stack primitives: `struct net_device`, `struct sk_buff`, netdev upper/lower links, RTNL and RCU traversal, per-CPU software stats, carrier state, Ethernet address helpers, protocol classification, and `netif_rx()`.
- Sysfs/device model support for `DEVICE_ATTR_*`, attribute groups, device-to-netdev conversion, and module USB driver registration.
- Kernel conversion and synchronization utilities: `kstrtobool`, `kstrtou8`, atomics, endian helpers, notifier chains, and `restart_syscall()`.

## Integration Points

- The parent network interface integrates as a `usbnet` WWAN device and carries the real USB data endpoint traffic.
- Userspace modem managers use the character device created by `cdc-wdm` for QMI management while the network interface carries data traffic.
- Userspace controls link framing with the parent netdev sysfs files under the `qmi` group: `raw_ip` switches ARPHRD/headers, `pass_through` exposes MAP frames, and `add_mux`/`del_mux` manage QMAP mux children.
- QMAP mux children integrate with the kernel stacked-netdev model through `netdev_upper_dev_link()` and `netdev_upper_dev_unlink()`, preserving a reference on the parent device while children exist.
- Device matching integrates through `MODULE_DEVICE_TABLE(usb, products)`, helper macros for fixed-interface and DTR-quirk entries, and `module_usb_driver(qmi_wwan_driver)`.
- Power management is shared between usbnet and `cdc-wdm` through `qmi_wwan_manage_power()` and `qmi_wwan_cdc_wdm_manage_power()`, which merge requests into `pmcount` and update `needs_remote_wakeup`.

## Risks

- Packet framing is mode-sensitive. Incorrect `RAWIP`, `MUX`, or `PASS_THROUGH` flag transitions can classify packets with the wrong link type or protocol.
- `raw_ip_store()` must not change a running netdev; bypassing that constraint would race packet handling, header length, MTU buffer sizing, and type-change notifiers.
- QMAP parsing trusts tightly validated length fields. Any off-by-one in `offset + len + header` checks or padding handling could drop valid aggregated packets or read beyond skb data.
- Mux child lifecycle depends on RTNL, RCU traversal, upper-device links, queued unregister, and parent `dev_hold()`/`dev_put()` pairing. Leaks or use-after-free risks concentrate around disconnect and sysfs delete paths.
- The DTR quirk deliberately keeps some devices awake and preserves modem QMI state. Changing the USB version heuristic or quirk table behavior can make affected modems stop responding after power-management transitions.
- `qmi_wwan_rx_fixup()` has firmware-workaround logic for missing or bogus Ethernet headers. MAC addresses that look like IP headers are rejected or rewritten because the heuristic depends on the first byte.
- The USB id table mixes broad class/subclass/protocol matches, fixed interface numbers, and vendor quirks. New entries can accidentally bind diagnostic, serial, or alternate functions if probe filters are insufficient.

## Test/Build Signals

- Build signal: the file must compile with the included USB, usbnet, cdc-wdm, CDC, netdevice, Ethernet, rtnetlink, and stats APIs; `BUILD_BUG_ON()` verifies `usbnet->data` can hold `struct qmi_wwan_state`.
- Module registration signal: `MODULE_DEVICE_TABLE(usb, products)` should emit modaliases for the device table, and `module_usb_driver(qmi_wwan_driver)` should register probe, disconnect, suspend, resume, and reset-resume callbacks.
- Probe signal: expected devices should either bind through `usbnet_probe()` or be explicitly rejected for known non-QMI cases such as two-endpoint diagnostic interfaces and the Quectel EC20 interface-0 quirk.
- Runtime signal: a successful bind creates a netdev with the `qmi` sysfs group and registers a `cdc-wdm` QMI control channel on the control interface.
- Packet-path signal: raw IPv4 and IPv6 packets should be accepted in raw-IP mode, Ethernet-mode firmware bugs should be repaired by header synthesis or destination rewrite, and pass-through mode should tag packets as `ETH_P_MAP`.
- Mux signal: writing valid mux ids from 1 through 254 to `add_mux` should create `qmimux%d` upper devices with `qmap/mux_id`; `del_mux` should unregister them and clear mux mode after the last child is gone.
- Power-management signal: suspend/resume should call both usbnet and the `cdc-wdm` subdriver when the callback is on the control interface, and DTR-quirk devices should assert DTR during bind and clear it during unbind.
