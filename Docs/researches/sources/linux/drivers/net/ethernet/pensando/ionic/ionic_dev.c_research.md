# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_dev.c

## Purpose
`ionic_dev.c` implements the Ionic hardware/device abstraction: BAR0 register setup, device information reads, firmware heartbeat and watchdog handling, doorbell workaround scheduling, controller-memory-buffer discovery/allocation, firmware device-command submission helpers, and generic queue/completion-queue primitives.

## Important APIs/Data Structures
Device setup APIs include `ionic_dev_setup()`, `ionic_dev_teardown()`, `ionic_init_devinfo()`, `ionic_map_cmb()`, and `ionic_heartbeat_check()`. Devcmd primitives include `ionic_dev_cmd_go()`, `ionic_dev_cmd_done()`, `ionic_dev_cmd_status()`, `ionic_dev_cmd_comp()`, and command builders for device, port, VF, queue, LIF, adminq, and CMB discovery operations. CMB APIs are `ionic_get_cmb()` and `ionic_put_cmb()`, exported in the `"NET_IONIC"` namespace. Queue APIs include `ionic_cq_init()`, `ionic_cq_service()`, `ionic_q_init()`, `ionic_q_post()`, and `ionic_q_is_posted()`.

Important state lives in `struct ionic_dev`: MMIO pointers, firmware heartbeat tracking, doorbell pages, interrupt registers, CMB bitmaps/physical bases, port info DMA memory, and cached dev info. Doorbell workaround work uses `ionic_doorbell_check_dwork()`, `ionic_doorbell_napi_work()`, and queue affinity helpers.

## Control Flow
`ionic_dev_setup()` validates BAR0, assigns typed MMIO pointers for dev-info, devcmd, interrupt status/control, checks the firmware signature, caches ASIC/firmware/serial data, validates the doorbell BAR, initializes watchdog/workqueue state, records doorbell physical/virtual bases, and initializes CMB locking. CMB mapping later either discovers a firmware-described CMB layout or falls back to classic BAR2 mapping, validates region sizes, and creates an allocation bitmap.

The watchdog timer periodically checks firmware status and heartbeat, schedules link-status checks, and enqueues deferred RX mode work if filter sync is needed. Firmware status/generation transitions enqueue LIF reset work. Doorbell workaround work schedules admin and queue NAPI on preferred CPUs if doorbells appear stale. Devcmd helpers copy command unions to MMIO, clear `done`, ring the devcmd doorbell, and later read status/completion.

Queue/CQ helpers initialize power-of-two ring metadata, post queue descriptors by advancing head and optionally ringing the doorbell, and service completion queues by repeatedly invoking callbacks while maintaining done-color wrap state.

## Dependencies
The file depends on Linux MMIO accessors, timers, workqueues, mutexes, bitmap allocation, DMA/PCI BAR metadata, jiffies timing, and Ionic firmware/register ABI headers. It calls into LIF code for deferred work, link checks, NAPI scheduling, queue state, and VF configuration wait paths.

## Integration Points
`ionic_bus_pci.c` calls setup, teardown, CMB mapping, and device/port commands during probe, remove, and reset. `ionic_lif.c`, `ionic_txrx.c`, `ionic_ethtool.c`, `ionic_aux.c`, `ionic_fw.c`, and RDMA auxiliary users use devcmd, queue, heartbeat, CMB, and doorbell helpers. Devlink info reports cached firmware/ASIC/serial values populated here.

## Risks
Firmware reset detection is timing-sensitive and coordinates multiple LIF state bits; missed transitions can leave the driver believing firmware is up or down incorrectly. CMB layout parsing assumes BAR2 and firmware layout units are correct; bad offsets are rejected, but address/unit mistakes would corrupt CMB users. Doorbell workaround scheduling must not run after queues or BARs are torn down. Devcmd submission is serialized by callers with `dev_cmd_lock`; any missing lock can interleave commands. Queue helpers require power-of-two descriptor counts and valid MMIO doorbell mappings.

## Test/Build Signals
Build signals include successful static ABI checks from `ionic_dev.h` and resolved exports for CMB helpers. Runtime signals include valid firmware signature, correct firmware/serial strings, watchdog heartbeat transitions, successful identify/init/reset/port commands, functioning doorbell workaround on affected ASICs, CMB allocation/zeroing/release, queue/CQ wrap behavior, and clean teardown of workqueue/timer/CMB state.
