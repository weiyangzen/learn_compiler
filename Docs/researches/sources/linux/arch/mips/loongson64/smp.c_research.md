# Research: sources/linux/arch/mips/loongson64/smp.c

## Purpose
- Implements Loongson64 SMP bring-up, IPI transport, CPU hotplug play-dead paths, and CPU clock gating hooks.

## Important APIs/Data Structures
- Per-CPU `cpu_state` tracks online/dead status; arrays such as `ipi_set0_regs[]` and `ipi_mailbox_buf[]` hold legacy IPI/MMIO mailbox addresses, while function pointers switch between CSR-based and legacy IPI backends.
- `loongson3_smp_ops` exports the platform SMP methods used by generic MIPS SMP code.

## Control Flow
- Setup discovers logical CPUs from `loongson_sysconf`, maps physical to logical IDs, probes the CSR or legacy IPI backend, initializes mailbox register tables, enables IPI delivery, and requests the per-CPU IPI IRQ. Secondary boot writes startup PC/SP/GP into a mailbox and later CPUs call `loongson3_init_secondary()` and `loongson3_smp_finish()`. Hotplug uses one of three `play_dead` implementations selected by CPU revision, then optionally gates core clocks through `LOONGSON_CHIPCFG` or `LOONGSON_FREQCTRL`.

## Dependencies
- Depends on topology and MMIO base arrays initialized in `env.c`, register offsets from `smp.h`, generic MIPS SMP and hotplug frameworks, and some workarounds flags.

## Integration Points
- Registered from `init.c` via `register_smp_ops()`, and also hooks CPU hotplug state transitions for clock enable/disable.

## Risks
- This file mixes topology, mailbox protocols, CP0 state, and revision-specific hotplug assembly, so regressions usually appear as non-booting secondaries or irrecoverable hotplug hangs.

## Test/Build Signals
- Strong signals are secondary CPU bring-up, working IPIs for reschedule/call-function, and successful CPU offline/online cycles on supported revisions.
