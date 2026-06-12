# Research: sources/linux/drivers/net/eql.c

## Purpose
This file implements the legacy Equalizer load-balancer for serial network interfaces. It creates a master `eql` netdevice that forwards outgoing packets across configured slave devices based on a simple load estimate derived from bytes queued and per-slave priority.

## Important APIs/Data Structures
- `equalizer_t`, `slave_queue_t`, and `slave_t` come from `linux/if_eql.h` and hold master state, the protected slave list, and per-slave configuration.
- `eql_netdev_ops` provides open, stop, private ioctl handling, and transmit.
- Private ioctls include `EQL_ENSLAVE`, `EQL_EMANCIPATE`, `EQL_GETSLAVECFG`, `EQL_SETSLAVECFG`, `EQL_GETMASTRCFG`, and `EQL_SETMASTRCFG`.
- `eql_timer()` periodically decays each slave's queued-byte estimate and removes down slaves.

## Control Flow
Module init allocates one `eql` netdevice, initializes timer and slave queue state in `eql_setup()`, and registers it. Opening the device initializes min/max slave limits and starts the periodic timer. Private ioctls add/remove slaves or get/set master/slave configuration, with write operations gated by `CAP_NET_ADMIN` and compat syscalls rejected. Transmit locks the slave queue, selects the lowest-load up slave, rewrites `skb->dev`, queues the skb to that slave with `dev_queue_xmit()`, and updates master TX counters; if no slave is available it drops the packet. Closing stops the timer and frees all slaves.

## Dependencies
The driver depends on the netdevice core, timers, spinlocks, `if_eql` UAPI structures, private ioctl dispatch, capability checks, user-copy helpers, traffic-control priority constants, and init-net device lookup by name.

## Integration Points
Userspace configures the driver through legacy private ioctls rather than rtnetlink. Slave devices are tracked by netdevice pointer with `netdev_hold()`/`netdev_put()`, marked with `IFF_SLAVE`, and must not already be EQL masters or slaves. The master device is type `ARPHRD_SLIP`, uses default EQL MTU from `if_eql.h`, and is intended for serial-style links.

## Risks
This is old ioctl-based code limited to `init_net` lookups and no compat-syscall support. It manipulates `dev->flags` directly for master/slave markers and relies on periodic cleanup for down slaves. The scheduling model is approximate and uses byte estimates rather than hardware queue feedback. Transmit calls `dev_queue_xmit()` while holding the EQL queue spinlock, which is a sensitive integration point for locking and latency.

## Test/Build Signals
Build depends on the EQL driver configuration and `linux/if_eql.h` definitions. Runtime signals include the module banner, registration of an `eql` netdevice, successful private ioctl configuration, `CAP_NET_ADMIN` enforcement on mutating ioctls, slave removal when links go down, TX packet increments when slaves exist, and TX drops when no usable slave is configured.
