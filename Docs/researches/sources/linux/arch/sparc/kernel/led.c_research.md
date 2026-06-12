# Research: sources/linux/arch/sparc/kernel/led.c

## Purpose
This module exposes simple control over the front-panel LED on supported SPARC systems. It supports direct on/off and toggle commands plus timer-driven blinking, including a mode where blink cadence follows system load.

## Important APIs and Data Structures
- `led_toggle()` switches the AUXIO LED bit.
- `led_blink()` is the timer callback that toggles the LED and re-arms itself.
- `/proc/led` handlers under `CONFIG_PROC_FS`: `led_proc_show()`, `led_proc_open()`, `led_proc_write()`, and `led_proc_ops`.
- Module lifecycle: `led_init()` and `led_exit()`.
- State: `led_blink_timer` and `led_blink_timer_timeout`.

## Control Flow
`led_init()` initializes the timer and, if procfs is enabled, creates `/proc/led`. Writes to `/proc/led` first cancel any active timer to make mode changes persistent. Accepted commands are `on`, `toggle`, a numeric interval in seconds, `load`, and the implicit fallback `off`. Numeric writes and `load` both call `led_blink()` immediately so the timer loop starts without waiting for a separate expiration.

The timer callback toggles the LED and computes the next expiration. When `led_blink_timer_timeout` is zero, the delay is based on `avenrun[0]`; otherwise it uses a fixed user-specified interval.

## Dependencies
- AUXIO LED accessors from `<asm/auxio.h>`.
- Timer, procfs, and seq_file infrastructure from the generic kernel.
- Load-average data via `<linux/sched/loadavg.h>`.

## Integration Points
- User space interacts entirely through `/proc/led`.
- Hardware integration is through AUXIO register helpers rather than a generic LED class device.

## Risks
- This is platform-specific legacy control; it bypasses the modern LED subsystem and assumes AUXIO semantics.
- Timer-driven blinking races are reduced by `timer_delete_sync()`, but behavior still depends on procfs command parsing and module lifetime being correct.
- Input parsing is intentionally simple; unsupported strings silently turn the LED off.

## Test/Build Signals
- Built as a loadable module via `module_init()`/`module_exit()`.
- `CONFIG_PROC_FS` changes visible behavior significantly because command/control lives under procfs.
- The file advertises its own module metadata and has obvious smoke-test signals: module load plus `/proc/led` read/write behavior.
