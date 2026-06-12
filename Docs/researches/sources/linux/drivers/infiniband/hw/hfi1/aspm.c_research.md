# Research: sources/linux/drivers/infiniband/hw/hfi1/aspm.c

## Purpose

`aspm.c` manages PCIe ASPM L1 power-saving behavior for HFI1 devices. It supports disabled, always-enabled, and dynamic modes. In dynamic mode, frequent receive-context interrupts temporarily disable ASPM for performance and a timer re-enables it after interrupt activity settles.

## Important APIs and Data Structures

- Module parameter `aspm` sets global `aspm_mode` to disabled, enabled, or dynamic.
- Hardware helpers include `aspm_hw_l1_supported`, `aspm_hw_set_l1_ent_latency`, `aspm_hw_enable_l1`, and exported `aspm_hw_disable_l1`.
- Device-level helpers `aspm_enable`, `aspm_disable`, `aspm_disable_inc`, and `aspm_enable_dec` maintain `dd->aspm_enabled` and `dd->aspm_disabled_cnt`.
- Context-level logic uses `rcd->aspm_lock`, `rcd->aspm_timer`, `rcd->aspm_intr_supported`, `rcd->aspm_intr_enable`, `rcd->aspm_enabled`, `rcd->aspm_ts_last_intr`, and `rcd->aspm_ts_timer_sched`.
- Public APIs include `__aspm_ctx_disable`, `aspm_disable_all`, `aspm_enable_all`, and `aspm_init`.

## Control Flow

`aspm_init` initializes the device ASPM lock, probes whether both downstream and upstream PCIe components support L1, initializes context timers for kernel receive contexts, programs slower L1 entry latency, disables L1 initially, and then enables ASPM according to `aspm_mode`.

`__aspm_ctx_disable` runs from receive-context interrupt handling when the inline wrapper in `aspm.h` decides the context supports dynamic ASPM. It records interrupt timestamps, detects two interrupts within `ASPM_TRIGGER_MS`, disables ASPM through a device-level counter if this context had ASPM enabled, and schedules or refreshes a timer. Timer refreshes are rate-limited by `ASPM_RESCHED_TIMER_MS`.

`aspm_ctx_timer_function` re-enables ASPM for the context by decrementing the device disable counter and enabling hardware only when the counter reaches zero. `aspm_disable_all` disables per-context interrupt tracking, deletes timers, disables hardware ASPM, and resets the disable counter. `aspm_enable_all` enables hardware ASPM and, in dynamic mode, re-enables per-context tracking.

## Dependencies

The file depends on HFI1 device/context structures from `aspm.h` and `hfi.h`, PCIe capability accessors, PCI config-space reads/writes, spinlocks, atomics, timers, ktime, jiffies conversion, and context reference helpers `hfi1_rcd_get_by_index` and `hfi1_rcd_put`.

## Integration Points

Receive interrupt paths call `aspm_ctx_disable` from the header, which may call `__aspm_ctx_disable`. Device initialization calls `aspm_init`; power-management or context lifecycle paths call `aspm_disable_all` and `aspm_enable_all` when PSM contexts open/close or when interrupt processing should be suspended. PCIe configuration changes affect both the endpoint and upstream parent bridge.

## Risks

- `aspm_disable_inc` increments `dd->aspm_disabled_cnt` every time a context transitions from enabled to disabled; correctness depends on each context timer eventually calling `aspm_enable_dec`.
- `aspm_disable_all` resets the counter after disabling timers and hardware. Races with context interrupt handling would be serious, so callers must coordinate lifecycle ordering.
- Hardware support requires access to the upstream PCIe component. Systems without `bus->self` cannot use L1 support through this driver.
- The A-step exception in `aspm_hw_l1_supported` treats endpoint L1 as supported even when capability reporting says otherwise; this is hardware-specific behavior.
- Dynamic thresholds are fixed constants. Too aggressive triggering can reduce performance by frequent PCI config writes; too lax triggering can leave ASPM enabled during interrupt bursts.

## Test and Build Signals

- Build signal: this file must compile with PCIe capability and timer APIs and is included through `aspm.o` in the HFI1 Makefile.
- Boot/module tests should cover `aspm=0`, `aspm=1`, and `aspm=2`.
- Dynamic-mode tests should generate paired receive interrupts within 1 ms and verify ASPM disables, timer scheduling occurs, and L1 re-enables after roughly 1 second without activity.
- Hardware validation should inspect endpoint and upstream `PCI_EXP_LNKCTL` ASPM bits before and after enable/disable paths.
- Teardown tests should verify timers are deleted before context/device removal and no underflow occurs in `aspm_disabled_cnt`.
