# Research: sources/linux/arch/riscv/kernel/cpu_ops_sbi.c

## Purpose
Implements the `cpu_operations` backend that uses the SBI Hart State Management extension for CPU start, stop, and stopped-state queries.

## Important APIs/Data Structures
- `const struct cpu_operations cpu_ops_sbi`.
- Helper ecalls: `sbi_hsm_hart_start()`, `sbi_hsm_hart_stop()`, `sbi_hsm_hart_get_status()`.
- Boot staging array `static struct sbi_hart_boot_data boot_data[NR_CPUS]`.
- Entry point `secondary_start_sbi[]` supplied by `head.S`.

## Control Flow
Starting a CPU fills `boot_data[cpuid]` with the idle task and its register-stack pointer, issues memory barriers, converts the boot-data address to physical, and invokes SBI HSM `HART_START` using `secondary_start_sbi` as the entry. Under hotplug, stop requests invoke `HART_STOP`, and cleanup code can query `HART_STATUS` to confirm the stopped state.

## Dependencies
Depends on SBI ecall support, hart-to-CPU mapping, task stack helpers, and the secondary boot assembly in `head.S`.

## Integration Points
Selected by `cpu_ops.c` when the HSM extension exists. It is then consumed by CPU hotplug and SMP bring-up code throughout the architecture.

## Risks
- Boot-data publication relies on memory ordering being correct across harts.
- Firmware errors surface as Linux errno mappings and can leave CPUs partially started or not fully stopped.

## Test/Build Signals
- `CONFIG_HOTPLUG_CPU` controls whether stop/status methods are compiled.
- Successful secondary bring-up via `secondary_start_sbi` and clean hotplug stop queries are the main runtime signals.
