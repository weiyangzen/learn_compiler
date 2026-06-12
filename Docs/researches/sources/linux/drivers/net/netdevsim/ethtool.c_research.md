# Research: sources/linux/drivers/net/netdevsim/ethtool.c

## Purpose
Ettool operation simulator for netdevsim netdevices. It provides controllable pause, coalesce, ring, channel, FEC, FEC stats, and timestamp-info behavior for selftests.

## Important APIs/Data Structures
The file installs `nsim_ethtool_ops` on each `struct netdevsim` netdevice. It reads and writes state stored in `ns->ethtool`, including pause parameters, coalesce settings, ring parameters, channel count, get/set error injection, and FEC configuration. Debugfs files under each port's `ethtool` directory expose error and reporting knobs.

## Control Flow
Getters copy stored state into ethtool output structures and synthesize fixed stats such as pause frame counts and FEC histograms. Setters validate minimal constraints, then copy requested state into the simulator. Channel changes call `netif_set_real_num_queues()` and, when the device is linked to a peer, synchronize and wake queues on both devices. FEC get/set can be forced to fail through debugfs. Initialization attaches ethtool ops, seeds ring maxima and pending values, enables pause stats reporting, initializes FEC to none, sets channels from the bus device queue count, and creates debugfs controls.

## Dependencies
It depends on ethtool netdevice operations, netdev queue management, debugfs, RCU peer lookup, mock PHC timestamp support, and netdevsim state from `netdevsim.h`.

## Integration Points
`nsim_ethtool_init()` is called during netdevsim netdevice creation. Userspace exercises these paths through `ethtool` netlink/ioctl commands and observes debugfs-controlled behavior under the associated simulated port directory. Peer queue wakeups integrate with `bus.c` link state.

## Risks
Most values are simulated and accepted without modeling hardware limits beyond queue-count and autoneg rejection for pause settings. Debugfs error injection can make FEC operations fail by design. Channel changes can affect linked peer queue state, so tests need to account for both endpoints. FEC active mode selection is derived from requested bits and may differ from real device policies.

## Test/Build Signals
Runtime signals include `ethtool -a`, coalesce, ring, channel, FEC, FEC stats, and timestamp-info commands returning simulator values; debugfs `get_err`/`set_err` forcing FEC errors; pause stat report toggles changing returned frame counters; ring max debugfs files affecting reported maxima; and queue count changes succeeding up to the simulated bus queue limit.
