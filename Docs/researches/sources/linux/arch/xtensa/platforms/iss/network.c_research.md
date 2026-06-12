# Research: sources/linux/arch/xtensa/platforms/iss/network.c

**Purpose**
Implements a host-backed network interface for the Xtensa ISS platform, currently using a TUN/TAP transport over simulator syscalls.

**Important APIs/Data Structures**
- Transport abstraction `struct iss_net_ops` and implementation `tuntap_ops`.
- Private device state `struct iss_net_private`.
- Netdevice operations including open/close/transmit/stat collection/change_mtu and timer-driven receive polling.
- Boot-time parser `iss_net_setup()` and module/platform init path `iss_net_init()`.

**Control Flow**
Boot arguments describe one or more `ethX=` simulator devices. For each, the code parses transport/mac/device parameters, allocates a platform/net device, and wires netdevice ops. At runtime `iss_net_open()` opens `/dev/net/tun` on the host and starts RX polling via a timer; `iss_net_rx()` allocates skbs, reads host packets, updates stats, and injects them into the network stack; transmit writes skbs back through the same simulator file descriptor.

**Dependencies**
- Linux netdevice, ethtool, timer, platform-device, and ethernet helpers.
- ISS `simcall` wrappers plus host TUN/TAP semantics (`TUNSETIFF`, `/dev/net/tun`).

**Integration Points**
- Optional ISS platform device built under `CONFIG_NET`.
- Uses the common `simcall.h` backend and registers as a normal Linux net device.

**Risks**
- Polling-based RX is simple but can miss performance targets or interact poorly with host latency.
- Configuration parsing is string-based and boot-argument driven, so malformed specs fail at runtime rather than compile time.
- The simulator ABI and host TUN/TAP behavior are both external dependencies.

**Test/Build Signals**
- Build signal: compiled only with `CONFIG_NET` in the ISS Makefile.
- Runtime signal: prints parse/open failures and device shutdown errors; successful operation appears as ordinary network traffic/stats.
