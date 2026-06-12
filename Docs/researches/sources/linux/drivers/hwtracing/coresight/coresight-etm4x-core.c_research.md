# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm4x-core.c

## Purpose
This file implements the CoreSight ETMv4/ETE source driver. It supports AMBA memory-mapped ETMv4 devices and platform/sysreg ETMv4 or ETE devices, discovers trace-unit capabilities, registers CoreSight sources, integrates perf/sysfs/configfs, programs ETMv4 trace registers, handles trace filtering, supports perf AUX pause/resume, and saves/restores trace state across CPU power transitions when required.

## Important APIs/Data Structures
Module parameters include `boot_enable` and `pm_save_enable`. `pm_save_enable` selects firmware-managed, never-save, or self-hosted ETM state save/restore behavior.

`etmdrvdata[NR_CPUS]` maps CPUs to ETMv4 private data. `delayed_probe` stores per-CPU probe arguments when a target CPU is offline during probe.

Access helpers include `etm4x_sysreg_read()`, `etm4x_sysreg_write()`, `ete_sysreg_read()`, `ete_sysreg_write()`, `etm4_init_sysreg_access()`, `etm4_init_iomem_access()`, and `etm4_init_csdev_access()`.

Enable/disable helpers include `etm4_enable_hw()`, `etm4_enable_trace_unit()`, `etm4_disable_hw()`, `etm4_disable_trace_unit()`, `etm4_enable_perf()`, `etm4_enable_sysfs()`, `etm4_disable_perf()`, `etm4_disable_sysfs()`, `etm4_pause_perf()`, and `etm4_resume_perf()`.

Configuration helpers include `etm4_set_default_config()`, `etm4_set_default_filter()`, `etm4_set_default()`, `etm4_config_trace_mode()`, `etm4_parse_event_config()`, `etm4_config_timestamp_event()`, and `etm4_set_event_filters()`.

Power-management helpers include `__etm4_cpu_save()`, `etm4_cpu_save()`, `__etm4_cpu_restore()`, `etm4_cpu_restore()`, and `etm4_cpu_pm_notify()`.

## Control Flow
Module init calls `etm4_pm_setup()` to register CPU PM and hotplug callbacks, then registers AMBA and platform drivers. Exit unregisters both drivers and clears PM/hotplug hooks.

Probe allocates `struct etmv4_drvdata`, maps MMIO if present, enables clocks/runtime PM, resolves CPU affinity, and runs `etm4_init_arch_data()` on the owning CPU. If the CPU is offline, probe stores a delayed probe record and `etm4_online_cpu()` completes registration later.

Architecture discovery chooses MMIO access when available or sysreg access otherwise, identifies ETMv4 versus ETE from `TRCDEVARCH`, unlocks OS/CoreSight locks, reads `TRCIDR*` capability registers, records comparator/counter/resource/context/VMID/timestamp/branch-broadcast features, applies CCITMIN errata fixups, detects FEAT_TRF trace filtering, and locks the component.

Device registration seeds a default config, gets platform data, registers a CoreSight processor source with `etm4_cs_ops`, creates the ETM perf CPU symlink, registers with the CoreSight configuration framework, stores `etmdrvdata[cpu]`, and optionally enables sysfs tracing at boot.

Perf enable validates CPU affinity, takes `CS_MODE_PERF`, parses perf attributes into `struct etmv4_config`, records the path trace ID, records pause state, and calls `etm4_enable_hw()`. Sysfs enable optionally enables an active configfs configuration, takes the raw spinlock, records trace ID, clears pause state, and uses an SMP call to program the owning CPU.

`etm4_enable_hw()` disables the trace unit, waits for idle, writes the full shadow config into hardware registers, manages power-up, and enables the trace unit unless the perf event starts paused. Disable paths turn off trace with ordering barriers, read back single-shot and counter state, disclaim the CoreSight device, and clear mode. Perf disable also records start/stop status in `struct etm_filters`.

## Dependencies
The driver depends on CoreSight core registration, CoreSight trace ID, CoreSight syscfg/cscfg, perf events, AMBA and platform buses, ACPI/OF matching, runtime PM and clocks, CPU hotplug and CPU PM notifiers, KVM trace filtering hooks, architecture sysreg accessors, and ETMv4 register definitions from `coresight-etm4x.h`.

## Integration Points
`coresight-etm4x-sysfs.c` exports `coresight_etmv4_groups` used during CoreSight registration. `coresight-etm4x-cfg.c` registers ETMv4 devices with the generic configuration framework. `coresight-etm-perf.c` builds paths and calls the source ops implemented here.

The source ops expose CPU ID, enable, disable, perf pause, and perf resume. Sink and path management stay in the CoreSight framework, while this file owns source programming and trace-unit state.

## Risks
Register access method selection is critical. MMIO is preferred when present to avoid broken sysreg paths; sysreg access requires explicit ISB/barrier sequencing around programming and status polling.

Trace filtering is split between TRCVICTLR fields and FEAT_TRF `TRFCR_EL1`. Incorrect filtering can leak excluded kernel, user, host, or guest trace packets.

The timestamp-event path consumes a counter and resource selector. If perf asks for generated timestamps and no counter/resource is free, enable must fail rather than silently produce misleading trace timing.

State save/restore is large and capability-dependent. Missing a register, restoring one not implemented, or mishandling paused state can corrupt trace after CPU low-power transitions.

The viewed source contains duplicated tokens in a few places, including a duplicated `else` in device naming and duplicated lock call/comment markers. If present in the compile unit, these are build hazards.

## Test/Build Signals
Build coverage should include AMBA ETMv4, platform/sysreg ETMv4, ETE, ACPI, OF, CPU PM, and optional implementation-defined feature configurations.

Runtime signals include `CPUx: etm vM.N initialized` or `CPUx: ete vM.N initialized` logs, PMU `cpuN` symlinks, successful cscfg registration, valid sysfs `mgmt`/`trcidr` visibility for the detected access method, perf AUX sessions with pause/resume, and CPU hotplug or CPU PM cycles that preserve active tracing when self-hosted save is selected.

