# Research: sources/linux/drivers/macintosh/via-pmu.c

## Purpose
`via-pmu.c` is the core PMU driver for Apple PowerBooks and some PowerMacs. It handles the VIA-to-PMU byte protocol, ADB transport, battery status, RTC, restart/shutdown, suspend/resume, `/dev/pmu`, `/proc/pmu`, backlight/IR LED hooks, and PMU environment interrupt distribution.

## Important APIs/Data Structures
- `via_pmu_driver` is the unified ADB driver when ADB is configured.
- `pmu_state` and `int_data_state[]` implement the request/interrupt state machines.
- `pmu_data_len[256][2]` encodes PMU command transmit/reply lengths.
- Exported APIs include `pmu_request()`, `pmu_queue_request()`, `pmu_poll()`, `pmu_poll_adb()`, `pmu_wait_complete()`, `pmu_suspend()`, `pmu_resume()`, `pmu_unlock()`, `pmu_enable_irled()`, and exported battery globals.
- `/dev/pmu` uses `struct pmu_private` ring buffers for interrupt event reads.

## Control Flow
`find_via_pmu()` locates/maps the PMU VIA, determines PMU kind from OF or classic Macintosh config, initializes interrupt masks and GPIO support, and calls `init_pmu()`. `arch_initcall` requests VIA/GPIO IRQs early, enables PMU interrupts, and polls until idle. Device init initializes backlight, battery metadata, and `/proc/pmu`. Requests are queued with length validation and started by `pmu_start()`, which sends bytes through the VIA handshake. `via_pmu_interrupt()` handles shift-register and interrupt-notify events, calls `pmu_sr_intr()` to advance send/read phases, starts interrupt-ack commands, completes requests outside the spinlock, and dispatches interrupt data through `pmu_handle_data()`. PMU interrupts update ADB replies/autopoll, brightness buttons, battery polling, environment events, and `/dev/pmu` ring buffers.

## Dependencies
The driver depends on ADB, PMU/Cuda command definitions, OF address/IRQ parsing, classic Mac VIA paths, PowerMac feature calls, procfs, miscdevice, suspend/syscore infrastructure, PCI and low-level sleep handlers on PPC32, RTC helpers, and optional backlight/input integrations.

## Integration Points
It sets `sys_ctrler = SYS_CTRLER_PMU`, backs unified ADB, exports PMU APIs for backlight/LED/APM/other drivers, exposes `/dev/pmu` and `/proc/pmu`, implements RTC get/set helpers, feeds PMU input events through `via_pmu_event()`, and registers platform suspend operations on supported PowerBooks.

## Risks
The file is highly stateful and timing-sensitive; comments explicitly call the driver messy. Request completion relies on callers keeping request storage alive until callbacks complete. Interrupt data buffering has only two slots, and `/dev/pmu` per-file ring buffers can drop events when full. Suspend paths are hardware-specific and can leave the PMU locked until `pmu_unlock()`. Battery calculations are legacy and partly model-specific.

## Test/Build Signals
Build requires the selected PMU/ADB/PowerMac configuration. Runtime signals include `PMU driver v... initialized`, working ADB devices through the PMU, readable `/proc/pmu/info` and battery files, `/dev/pmu` event reads, RTC get/set, battery updates on tick/environment interrupts, backlight/LED integration, and successful suspend/resume on supported PPC32 PowerBooks.
