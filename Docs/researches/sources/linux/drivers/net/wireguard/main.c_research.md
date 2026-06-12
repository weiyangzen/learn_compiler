# Research: sources/linux/drivers/net/wireguard/main.c

## Purpose
This file is the WireGuard module entry point. It orders subsystem initialization, DEBUG selftests, and teardown for allowed IPs, Noise crypto state, peers, devices, and generic netlink.

## Important APIs/Data Structures
- `wg_mod_init()` is the module initializer.
- `wg_mod_exit()` is the module exit routine.
- Module metadata advertises license, description, author, version, rtnl-link alias, and generic-netlink family alias.

## Control Flow
Initialization first creates the allowed-IP slab, optionally runs DEBUG selftests, initializes Noise constants, starts peer infrastructure, registers WireGuard device/rtnl support, and finally registers generic netlink. Error paths unwind in reverse order. Exit unregisters generic netlink, device support, peer infrastructure, and the allowed-IP slab.

## Dependencies
It depends on local version, device, noise, queueing, ratelimiter, and netlink headers, plus the UAPI WireGuard family name and Linux module/init/genetlink/rtnetlink APIs.

## Integration Points
- Calls into `allowedips`, `noise`, `peer`, `device`, `netlink`, queue counter selftests, and ratelimiter selftests.
- Module aliases let autoloading occur for rtnetlink `wireguard` link creation and WireGuard generic-netlink family use.

## Risks
- Init order is significant: netlink must not expose configuration before devices/peers are ready.
- Error-label ordering must remain paired with successful initialization steps to avoid leaks or double uninit.
- DEBUG selftest failures intentionally abort module load with `-ENOTRECOVERABLE`.

## Test/Build Signals
- Building the module checks all init/uninit symbols.
- DEBUG builds run allowed-IP, packet counter, and ratelimiter selftests at load time.
- Runtime signals are module load/unload logs and availability of rtnl link and netlink aliases.
