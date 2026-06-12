# Research: sources/linux/arch/x86/kernel/cpu/mce/core.c

## Purpose
This is the central x86 Machine Check Exception engine. It owns record creation, logging, notifier dispatch, corrected-error polling, fatal exception handling, CPU rendezvous for broadcast machine checks, per-CPU bank initialization, sysfs and hotplug integration, timers, and overall MCE policy state.

## Important APIs/data structures
- Global policy/state:
  - `struct mca_config mca_cfg`
  - `struct mce_vendor_flags mce_flags`
  - per-CPU `mce_num_banks`, `mce_banks_array`, `mce_poll_banks`, `hw_errs_seen`
- Logging/dispatch:
  - `mce_prep_record_common()`, `mce_prep_record_per_cpu()`, `mce_prep_record()`
  - `mce_log()`
  - `x86_mce_decoder_chain`, `mce_register_decode_chain()`
- Runtime handlers:
  - `machine_check_poll()`
  - `do_machine_check()`
  - `mce_severity()` from `severity.c`
- CPU init/lifecycle:
  - `mca_bsp_init()`, `mcheck_cpu_init()`, `mcheck_cpu_clear()`
  - `mcheck_init()`, `mcheck_late_init()`, `mcheck_init_device()`
- Userspace/sysfs paths:
  - MCE sysfs bus/device creation, bank attributes, `ignore_ce`, `cmci_disabled`, `check_interval`

## Control flow
Initialization begins with `mcheck_init()`, which registers notifier consumers and prepares work/irq_work for deferred record processing. `mca_bsp_init()` inspects global MCG capabilities, sets vendor flags such as `smca`, `succor`, and `overflow_recov`, chooses accurate RIP reporting, enables software-error-recovery policy, and applies vendor-wide quirks. For each CPU, `mcheck_cpu_init()` discovers the number of MCA banks, allocates the lockless event pool, enables generic and vendor-specific MCA features, initializes bank control MSRs, sets up polling timers, and enables CR4.MCE.

Corrected or pre-existing errors are handled by `machine_check_poll()`. It gathers global context, scans enabled banks, tracks CMCI storms, filters out irrelevant states, reads auxiliary registers, computes severity, logs or queues events, and clears bank status. Fatal or signaled errors enter `do_machine_check()`. That handler gathers state, checks for ancient-P5/Winchip fallback paths, applies Intel/Zen quirks, determines whether recovery is possible, synchronizes CPUs for broadcast machine checks using monarch/subject ordering, scans banks in an ordered way to avoid duplicate shared-bank logging, logs severe events, clears hardware state when safe, and either panics, kills user tasks, poisons pages, or invokes extable-based kernel recovery.

Outside exception context, records flow through `mce_log()` into the genpool-backed llist and are later processed by workqueue notifiers. The file also owns polling timers, syscore suspend/resume behavior, per-CPU sysfs device creation, CPU hotplug callbacks, and legacy boot-option parsing (`mce=...`, `nomce`).

## Dependencies
- Nearly every x86 MCE support file: `severity.c`, `genpool.c`, vendor handlers, threshold handling, and optional APEI or legacy mcelog.
- Core kernel facilities: workqueues, irq_work, timers, task_work, CPU hotplug, sysfs, debugfs, RAS memory failure, kexec, tracing, and notifier chains.
- Low-level x86 exception/trap, MSR, APIC, FRED/IDT entry, and topology helpers.

## Integration points
- The notifier chain is the main integration surface for decoders, `/dev/mcelog`, APEI persistence, and other consumers.
- Vendor backends plug in through `mce_intel_feature_init()`, `mce_amd_feature_init()`, and helper callbacks for filtering, clearing, and address usability.
- Sysfs under the `machinecheck` bus and CPU hotplug callbacks expose and maintain runtime policy.
- RAS memory failure handling and task_work integration connect hardware poison reporting to memory management and process signaling.

## Risks
- This file executes partly in #MC context, where normal locking and instrumentation assumptions do not hold. Small mistakes can deadlock or corrupt state during fatal hardware failures.
- The monarch/subject rendezvous and shared-bank clearing logic are complex and timing-sensitive, especially during CPU hotplug or crash-kernel transitions.
- Recovery policy depends on accurate severity grading, address usability, and extable metadata; bugs here can turn recoverable errors into panics or vice versa.
- The file mixes boot-time policy, interrupt-time logging, userspace interfaces, and power-management behavior, so regressions can surface far from the edited area.

## Test/build signals
- Build signals: optional branches depend on `CONFIG_MEMORY_FAILURE`, `CONFIG_DEBUG_FS`, `CONFIG_X86_FRED`, vendor configs, APEI, and legacy mcelog support.
- Runtime signals: MCE tracepoints, sysfs/device creation under `machinecheck`, debugfs `mce/`, correct panic behavior on injected fatal errors, polling timer behavior, and CPU hotplug/suspend-resume stability.
