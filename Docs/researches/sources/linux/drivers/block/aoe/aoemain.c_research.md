# Research: sources/linux/drivers/block/aoe/aoemain.c

## Purpose
This file is the AoE module lifecycle wrapper. It initializes the subsystem components in dependency order, creates the shared workqueue, registers the block major, and starts a periodic discovery timer.

## Important APIs/Data Structures
- `struct workqueue_struct *aoe_wq`: global workqueue shared by other AoE components.
- `static struct timer_list timer`: periodic discovery timer.
- `static void discover_timer(struct timer_list *t)`: timer callback that reschedules itself and broadcasts AoE config requests.
- `static int __init aoe_init(void)` and `static void __exit aoe_exit(void)`: module init/exit.

## Control Flow
- `aoe_init()` allocates the workqueue first, then initializes components in a strict order:
  1. `aoedev_init()`
  2. `aoechr_init()`
  3. `aoeblk_init()`
  4. `aoenet_init()`
  5. `aoecmd_init()`
  6. `register_blkdev(AOE_MAJOR, DEVICE_NAME)`
- If all succeed, it logs the driver version, arms the timer, and immediately runs `discover_timer()` once to trigger initial device discovery.
- On any failure, it unwinds in reverse dependency order.
- `aoe_exit()` stops the timer, shuts down transport and protocol paths, unregisters the block major, tears down char/device/block layers, and finally destroys the workqueue.

## Dependencies
- All other AoE implementation files.
- Linux timer, block registration, workqueue, and module infrastructure.

## Integration Points
- This file is the only module entry/exit point for the AoE stack.
- The shared `aoe_wq` is consumed by `aoecmd.c` and `aoedev.c`.
- Periodic config discovery feeds `aoecmd_cfg()`, which in turn drives `aoedev` creation and `aoeblk` disk allocation.

## Risks
- Init ordering matters because later components assume earlier ones already exist, especially the workqueue, device registry, and transport layer.
- The periodic timer always rediscoveries every minute; that is intentional but means the subsystem continuously re-enters its config path even after devices are established.

## Test/Build Signals
- Module log `"aoe: AoE v%s initialised."` is the main positive signal.
- Failure path logs `"aoe: initialisation failure."`.
- Runtime signals include periodic broadcast discovery and clean teardown without leftover workqueue activity.
