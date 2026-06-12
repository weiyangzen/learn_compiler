# Research: sources/linux/net/ipv4/ipconfig.c

## Purpose
`ipconfig.c` performs early boot IPv4 autoconfiguration for root-over-network and related boot flows. It parses `ip=`, `nfsaddrs=`, `dhcpclass=`, and `carrier_timeout=` parameters, opens candidate devices, obtains or applies IPv4 configuration through static settings, DHCP, BOOTP, or RARP, sets interface addresses/routes, records DNS/NTP/root server data, and exposes selected data through `/proc/net`.

## Important APIs and Data Structures
- Main dispatcher and setup: `ip_auto_config()`, `ip_auto_config_setup()`, `nfsaddrs_config_setup()`, `vendor_class_identifier_setup()`, `set_carrier_timeout()`, and `root_nfs_parse_addr()`.
- Device/setup helpers: `wait_for_devices()`, `ic_open_devs()`, `ic_close_devs()`, `ic_setup_if()`, `ic_setup_routes()`, and `ic_defaults()`.
- Dynamic protocols: `ic_dynamic()`, RARP `ic_rarp_recv()` / `ic_rarp_send_if()`, BOOTP/DHCP `ic_bootp_recv()` / `ic_bootp_send_if()`, `ic_dhcp_init_options()`, `ic_bootp_init_ext()`, and `ic_do_bootp_ext()`.
- Proc helpers: `pnp_seq_show()`, `ipconfig_proc_net_init()`, `ipconfig_proc_net_create()`, and `ntp_servers_show()`.
- Core data structures include `struct ic_device`, `struct bootp_pkt`, `struct packet_type`, `struct sockaddr_in`, global `ic_*` address/protocol variables, nameserver/NTP arrays, and root server path/address globals.

## Control Flow
Boot parameters are parsed before late init. `ip_auto_config_setup()` either enables a dynamic protocol (`dhcp`, `bootp`, `rarp`, `both`, `on`) or splits the static colon-separated fields into local IP, server, gateway, netmask, hostname/domain, device, protocol, DNS, and NTP settings.

`ip_auto_config()` runs as a `late_initcall`. It initializes proc entries, exits if disabled, waits for netdevices, opens candidate devices, waits for carrier, and chooses static or dynamic configuration. Dynamic mode registers packet handlers, broadcasts DHCP/BOOTP and/or RARP requests across suitable devices with retries and exponential timeout, receives one matching reply under `ic_recv_lock`, parses options, and records the chosen device and server data.

After an address is known, defaults fill in hostname, root server, and netmask. The code logs the final configuration, sets the interface address/netmask/broadcast/optional MTU through `devinet_ioctl()` and `dev_set_mtu()`, installs a default route if a gateway is present, and closes all unselected devices except lowers of the selected stacked interface.

## Dependencies
This file depends on initcall and `__setup` boot parameter infrastructure, init net namespace devices, RTNL, ARP/RARP packet types, raw BOOTP/DHCP packet construction, IPv4 route and devinet ioctls, procfs/seq_file, NFS/CIFS root globals, UTS name storage, random transaction IDs, checksums, timers/jiffies, and compile-time `IPCONFIG_*` feature flags.

## Integration Points
- Root NFS/CIFS boot uses `root_server_addr` and `root_server_path` populated here.
- `/proc/net/pnp` and `/proc/net/ipconfig/ntp_servers` expose final boot configuration.
- Network device drivers must be probed and carrier-ready before dynamic discovery succeeds.
- DHCP/BOOTP replies can set host/domain/root path, gateway, DNS, NTP, and MTU.
- `late_initcall(ip_auto_config)` runs after core networking exists but before userspace depends on network root.

## Risks
- This code runs early, mostly in `init_net`, with limited userspace recovery; failures can prevent network-root boot.
- Dynamic replies are accepted one at a time under a global spinlock; stale or mismatched XIDs/MACs must be rejected.
- BOOTP/DHCP option parsing is bounded by packet total length and extension length; malformed options can otherwise walk past valid data.
- Device selection must avoid loopback and dummy devices while supporting user-selected names and stacked lower devices.
- Retrying forever for NFS/CIFS root is intentional but can hide persistent network misconfiguration.

## Test/Build Signals
- Build variants should cover static-only, DHCP, BOOTP, RARP, procfs, NFS root, and CIFS root configurations.
- Boot tests should cover `ip=off`, static `ip=` fields, `ip=dhcp`, `ip=bootp`, `ip=rarp`, selected `user_dev_name`, `dhcpclass=`, DHCP client identifier syntax, `carrier_timeout=`, and root-server address parsing from root path.
- Runtime signals include configured interface address/netmask/broadcast, default route, DNS/NTP proc output, selected bootserver/rootserver logging, DHCP option parsing, and correct cleanup of unselected devices.
