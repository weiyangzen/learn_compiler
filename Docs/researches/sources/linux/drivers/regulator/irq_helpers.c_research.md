# Research: sources/linux/drivers/regulator/irq_helpers.c

## Purpose
This file implements generic IRQ-backed regulator event/error notification helpers. It lets PMIC drivers map one IRQ into regulator events, cache regulator error flags, optionally keep the IRQ disabled while the hardware condition is active, and trigger recovery or forced shutdown after repeated failures.

## Important APIs/Data Structures
`struct regulator_irq` combines public `regulator_irq_data`, copied `regulator_irq_desc`, IRQ number, retry count, and delayed work. Exported APIs are `regulator_irq_helper()`, `regulator_irq_helper_cancel()`, and `regulator_irq_map_event_simple()`. Per-regulator error state lives in `struct regulator_err_state` entries inside `rdata.states`.

## Control Flow
The threaded ISR calls the descriptor `map_event()` callback, handles retry/error cases, optionally skips events for disabled regulators, disables the IRQ for level-triggered conditions, sends notifier-chain events, and caches error flags. Delayed work calls `renable()` when supplied, clears cached errors when conditions disappear, reschedules retries, or calls `die()`/`hw_protection_trigger()` after fatal retry limits.

## Dependencies
The helper uses Linux IRQ APIs, delayed work queues, spinlocks on `rdev->err_lock`, regulator notifier chains, `regulator_err2notif()`, and reboot/hardware-protection support.

## Integration Points
PMIC drivers supply `struct regulator_irq_desc` callbacks and the affected `struct regulator_dev` array. Consumers receive standard regulator notifications and can query cached error flags when `use_cached_err` is enabled.

## Risks
The callback contract is strict: incorrect `map_event()` results can notify the wrong regulator or leave IRQs disabled. `regulator_irq_helper_cancel()` sets a local `h = NULL` instead of clearing `*handle`, so callers should not assume the pointer is nulled. Fatal recovery paths can intentionally power off the system.

## Test/Build Signals
Build requires IRQ, workqueue, reboot, and regulator notifier symbols. Runtime tests should cover simple-event mapping, retry with `REGULATOR_FAILED_RETRY`, `skip_off`, delayed IRQ re-enable, cached error clearing, fatal-count recovery, and cancellation while delayed work is pending.
