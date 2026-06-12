# Research: sources/linux/arch/s390/kernel/time.c

## Purpose
- Owns s390 timekeeping setup: TOD clocksource registration, per-CPU clock-comparator event devices, persistent clock conversion, and Server Time Protocol (STP) synchronization plus sysfs control.

## Important APIs and Data Structures
- `time_early_init()`: seeds vDSO TOD delta and reads PTFF-provided epoch/leap-second offsets when available.
- `time_init()`: registers the TOD clocksource, external interrupts, and boot CPU timer state.
- `init_cpu_timer()` and `s390_next_event()`: configure per-CPU clock-event devices backed by the clock comparator.
- STP state includes `clock_sync_word` per CPU, `clock_sync_flags`, `stp_info`, `stp_page`, `stp_work`, and the `stp_subsys` sysfs interface.

## Control Flow
- Early init queries PTFF capabilities, records the LPAR epoch offset, and captures initial leap seconds so persistent-clock reads can be translated to Unix time.
- `time_init()` resets STP attachment, registers comparator and timing-alert external interrupts, registers the TOD clocksource, then enables per-CPU comparator plus virtual timer support on the boot CPU.
- `get_phys_clock()` returns a physical clock only when per-CPU sync bits indicate synchronized state; STP machine checks and timing alerts clear or refresh that state.
- STP work runs on a single-threaded workqueue, enables/controls STP via CHSC, fetches `sstpi` info, and if needed stops all online CPUs together to run `stp_sync_clock()`, which updates global TOD offsets and per-CPU comparator state.
- Sysfs attributes expose CTN, leap seconds, timing mode/state, offsets, and `online` control for the `stp` subsystem.

## Dependencies
- s390 TOD/PTFF/CHSC/STP instructions and firmware formats, vDSO time data, generic clocksource/clockevents APIs, workqueues, timers, and stop-machine.
- External interrupt registration and lowcore timer/comparator fields.

## Integration Points
- vDSO time fast paths consume `vdso_k_time_data->arch_data.tod_delta` and `VDSO_CLOCKMODE_TOD`.
- `vtime.c` depends on `init_cpu_timer()`/`vtime_init()` sequencing for per-CPU time accounting.
- Exported helpers `get_phys_clock()` and `stp_enabled()` are consumed by other kernel components.

## Risks
- Clock synchronization touches global and per-CPU state under stop-machine; incorrect delta application would skew timekeeping system-wide.
- STP state transitions are asynchronous and hardware-driven, so sequence counters and sync bits must be maintained carefully to avoid false “in sync” reads.
- Sysfs exposure of STP status must tolerate unsupported or invalid-data cases cleanly.

## Test/Build Signals
- Boot should register the `tod` clocksource, comparator clockevent devices, and STP sysfs subsystem without panics.
- Runtime signals include monotonic scheduler clock behavior, working clock-comparator interrupts, and sensible `/sys/devices/system/stp/*` values on STP-capable systems.
