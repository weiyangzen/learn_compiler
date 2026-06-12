# Research: sources/linux/drivers/net/netconsole.c

## Purpose
Network console driver that sends kernel log messages over UDP using netpoll, including crash/IRQ-safe paths. It supports boot/module parameter targets and optional dynamic configfs targets with basic or extended console formats.

## Important APIs/Data Structures
`struct netconsole_target` stores list/configfs linkage, optional userdata/sysdata buffers, per-target stats, state, extended/release flags, `struct netpoll`, a fixed send buffer, and resume work. Target states are `STATE_DISABLED`, `STATE_ENABLED`, and `STATE_DEACTIVATED`. The file defines two `struct console` instances (`netconsole` and `netconsole_ext`), a netdevice notifier, configfs item types when `CONFIG_NETCONSOLE_DYNAMIC` is enabled, and module parameters `netconsole=` and `oops_only`.

## Control Flow
Initialization parses semicolon-separated command-line targets, allocates default targets, parses netpoll endpoint syntax, runs `netpoll_setup()`, creates the workqueue, registers the netdevice notifier, initializes configfs, and registers the needed console formats. Console writes iterate enabled targets of the matching format under the console device lock, skip when `oops_only` is set outside oops context, then send basic messages in chunks or extended messages with optional release/userdata/sysdata and fragmentation metadata. Dynamic configfs `enabled` transitions set up or tear down netpoll targets, while parameter writes are blocked when a target is enabled. Netdevice events deactivate or disable targets on unregister, release, or join, clean up netpoll outside the spinlock, and can schedule resume when a matching device is registered or renamed.

## Dependencies
The file depends on console/nbcon APIs, netpoll UDP send/setup/cleanup, configfs for dynamic targets, netdevice notifiers, workqueues, rtnl locking, IP/MAC parsers, u64 stats, utsname release data, and optional IPv6 parsing.

## Integration Points
It registers as kernel consoles named `netcon` and `netcon_ext`. Netpoll bridges directly to a selected network interface without normal socket setup. Configfs exposes `/sys/kernel/config/netconsole/` targets and userdata controls when enabled. Netdevice notifier integration keeps targets aligned with interface rename/removal and avoids sending through enslaved or released devices.

## Risks
The write path must be atomic-safe and uses a spinlock, so all cleanup requiring sleep is deferred through cleanup lists and workqueues. Long extended messages require custom fragmentation and careful buffer accounting. Dynamic userdata/sysdata updates must stay consistent with live target iteration. Auto-resume after unregister is intentionally stateful and can be confused by name/MAC reuse. Misconfigured netpoll endpoints fail at enable time and may leave dynamic targets disabled.

## Test/Build Signals
Build signals include late initcall/module exit, optional `CONFIG_NETCONSOLE_DYNAMIC`, `CONFIG_NETCONSOLE_EXTENDED_LOG`, and `CONFIG_NETCONSOLE_PREPEND_RELEASE` paths. Runtime signals include `network logging started`, endpoint banner logs, UDP packets arriving at the remote target, configfs target creation/enabling, `transmit_errors` increments on drops or ENOMEM, deactivation logs on netdev unregister/join/release, and successful resume when the target interface reappears.
