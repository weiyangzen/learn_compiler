# Research: sources/linux/drivers/net/ethernet/intel/e1000e/ptp.c

## Purpose
`ptp.c` registers and services the e1000e PTP Hardware Clock for devices with hardware timestamp support. It implements PHC frequency adjustment, time adjustment, get/set time, optional cross timestamp support with ART, and overflow maintenance for the cyclecounter/timecounter pair.

## Important APIs and Data Structures
- `e1000e_ptp_init()` installs `struct ptp_clock_info`, selects `max_adj` by MAC generation and timestamp clock source, starts overflow work, and registers the PHC.
- `e1000e_ptp_remove()` cancels delayed overflow work and unregisters the PHC.
- PHC callbacks include `e1000e_phc_adjfine()`, `e1000e_phc_adjtime()`, `e1000e_phc_gettimex()`, `e1000e_phc_settime()`, and `e1000e_phc_enable()`.
- Under `CONFIG_E1000E_HWTS`, `e1000e_phc_getcrosststamp()` uses `e1000e_phc_get_syncdevicetime()` to produce system/device cross timestamps.
- Uses `struct e1000_adapter` fields such as `ptp_clock_info`, `ptp_clock`, `systim_lock`, `cc`, `tc`, `ptp_delta`, and `systim_overflow_work`.

## Control Flow
Initialization exits immediately when `FLAG_HAS_HW_TIMESTAMP` is absent. Otherwise it copies the static `ptp_clock_info`, names the clock from the permanent MAC address, chooses a `max_adj` value by `hw->mac.type`, optionally enables cross timestamping when hardware and CPU ART support align, schedules overflow maintenance, and registers the PTP clock.

Frequency adjustment reads the base TIMINCA value, locks `systim_lock`, scales the increment with `adjust_by_scaled_ppm()`, writes `TIMINCA`, records the delta, and unlocks. Time adjustment and set time modify the kernel timecounter under the same lock. Get time reads SYSTIM with a `ptp_system_timestamp`, converts cycles through `timecounter_cyc2time()`, and returns a `timespec64`.

Overflow work periodically reads the timecounter and reschedules itself. Removal cancels that work before unregistering the PHC.

## Dependencies
- Includes `e1000.h`; optionally includes clocksource, ktime, and TSC/ART headers under `CONFIG_E1000E_HWTS`.
- Depends on PTP core APIs, kernel timecounter/cyclecounter helpers, delayed work, spinlocks, register access macros, and e1000e helpers such as `e1000e_get_base_timinca()` and `e1000e_read_systim()`.
- Uses timestamp registers from `regs.h`, including `TIMINCA`, `TSYNCRXCTL`, `TSYNCTXCTL`, SYSTIM, SYSSTMP, and PLTSTMP registers.

## Integration Points
- Netdev/PCI initialization calls `e1000e_ptp_init()` after timestamp-capable hardware is configured.
- Driver teardown and device removal call `e1000e_ptp_remove()`.
- User space reaches these callbacks via `/dev/ptp*`, `phc2sys`, `ptp4l`, and ethtool timestamp info paths.
- Cross timestamping integrates with kernel timekeeping through `get_device_system_crosststamp()`.

## Risks
- SYSTIM reads can be non-monotonic, as noted in the file, so time consumers rely on timecounter handling and locking.
- Wrong `max_adj` selection can allow invalid PHC frequency adjustments for a clock source.
- Cross timestamping is timing-sensitive and can return `-ETIMEDOUT` if hardware does not complete sync quickly.
- Overflow work must be canceled before unregistering to avoid use-after-free of adapter state.

## Test and Build Signals
- Build signals include e1000e compilation with and without `CONFIG_E1000E_HWTS`.
- Runtime signals include PHC registration logs, presence of `/dev/ptp*`, successful `phc_ctl`/`testptp` get/set/adj operations, and stable overflow work without warnings.
- Cross timestamp paths need hardware with supported MAC generation and CPU ART support.
