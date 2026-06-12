# Research: sources/linux/arch/riscv/kernel/paravirt.c

## Purpose
Initializes RISC-V paravirtualized steal-time accounting using the SBI STA extension.

## Important APIs/Data Structures
- Boot parameter parser `parse_no_stealacc()` registered with `early_param("no-steal-acc", ...)`.
- Per-CPU shared memory `DEFINE_PER_CPU(struct sbi_sta_struct, steal_time)`.
- Feature helpers `has_pv_steal_clock()`, `sbi_sta_steal_time_set_shmem()`, `pv_time_cpu_online()`, `pv_time_cpu_down_prepare()`, `pv_time_steal_clock()`, `pv_time_init()`.
- Static keys `paravirt_steal_enabled` and `paravirt_steal_rq_enabled`, plus `static_call_update(pv_steal_clock, ...)`.

## Control Flow
During init, the code probes SBI spec/version support for the STA extension. If present, it registers CPU hotplug callbacks so each CPU publishes or disables its steal-time shared-memory address on online/offline transitions. It then updates the static call used to fetch steal time, turns on static keys for global and optionally runqueue-based accounting, and logs activation. Runtime reads of steal time use a sequence-check loop to obtain a consistent 64-bit value from the per-CPU shared structure.

## Dependencies
Depends on SBI ecall support, CPU hotplug, static calls/keys, per-CPU memory, and scheduler cputime infrastructure.

## Integration Points
Connects firmware-provided steal-time accounting to the generic paravirt scheduler accounting path for RISC-V guests.

## Risks
- Shared-memory sequencing must be obeyed precisely or readers can observe torn steal-time values.
- If disabling steal accumulation via boot arg, only part of the paravirt accounting feature is enabled.

## Test/Build Signals
- Boot log `SBI STA extension detected` and `Computing paravirt steal-time` are direct runtime signals.
- CPU online/offline transitions exercise the shmem registration path.
