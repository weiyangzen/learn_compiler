# Research: sources/linux/arch/xtensa/kernel/smp.c

**Purpose**
Provides Xtensa SMP bring-up, CPU hotplug coordination, IPI dispatch, and system-wide cache/TLB shootdown helpers.

**Important APIs/Data Structures**
- CPU discovery and startup: `smp_init_cpus()`, `__cpu_up()`, `secondary_start_kernel()`.
- IPI transport: `ipi_init()`, `arch_send_call_function_*()`, `arch_smp_send_reschedule()`, `smp_send_stop()`.
- Hotplug hooks: `__cpu_disable()`, `__cpu_die()`, `arch_cpu_idle_dead()`, `cpu_die()`.
- System-wide flush helpers: `flush_tlb_*()`, `flush_cache_*()`, `flush_icache_range()`.

**Control Flow**
Boot CPU discovers core count from `SYSCFGID`, marks possible/present CPUs, and later starts secondaries by publishing startup state and toggling MX run-stall bits. Secondary CPUs reinitialize MMU/trap state, attach to `init_mm`, enable local timer/IRQ state, and enter the generic idle loop. At runtime, IPI interrupts read and clear `MIPICAUSE`, dispatch call-function/reschedule/stop messages, and cache or TLB flush helpers fan out local operations to every CPU with `on_each_cpu()`.

**Dependencies**
- Linux SMP, CPU hotplug, scheduler, IRQ, and seq_file infrastructure.
- Xtensa MMU, MX registers, timer setup, platform helpers, and cache/TLB primitives.
- Requires `XCHAL_HAVE_S32C1I` for SMP correctness.

**Integration Points**
- Boot handshake depends on `kernel/setup.c` calling `smp_init_cpus()` and on low-level secondary entry assembly/start-info.
- Uses `secondary_trap_init()` from `kernel/traps.c` and `local_timer_setup()` from `kernel/time.c`.
- Exports `flush_icache_range()` for modules and other architecture code.

**Risks**
- Cross-CPU startup relies on cache-visible shared variables (`cpu_start_id`, `cpu_start_ccount`) and explicit barriers; any ordering bug becomes intermittent boot/hotplug failure.
- IPI stop paths end in machine halt, so message misrouting is catastrophic.
- System-wide shootdowns are coarse and expensive; overuse can hide correctness bugs behind performance regressions.

**Test/Build Signals**
- Build signal: only valid for SMP-capable Xtensa configs and hotplug sections compile under `CONFIG_HOTPLUG_CPU`.
- Runtime signal: logs core count/ID and reports secondary-boot failures; `/proc/interrupts` IPI lists consume `show_ipi_list()`.
