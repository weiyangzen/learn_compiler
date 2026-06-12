# Research: sources/linux/arch/riscv/kernel/cpu_ops_spinwait.c

## Purpose
Implements the legacy spinwait secondary-CPU bring-up backend where non-boot harts poll shared boot-data arrays until the boot CPU fills them in.

## Important APIs/Data Structures
- `const struct cpu_operations cpu_ops_spinwait`.
- Shared arrays `__cpu_spinwait_stack_pointer[NR_CPUS]` and `__cpu_spinwait_task_pointer[NR_CPUS]` in `.data`.
- `cpu_update_secondary_bootdata()` and `spinwait_cpu_start()`.

## Control Flow
`spinwait_cpu_start()` delegates to `cpu_update_secondary_bootdata()`, which maps the logical CPU to its hart ID, validates the hart ID against `NR_CPUS`, publishes the idle task pointer and task pt_regs pointer with a barrier and `WRITE_ONCE`, and returns. Secondary assembly in `head.S` reads these arrays and proceeds once populated.

## Dependencies
Uses hart mapping, task stack helpers, SMP barriers, and declarations from `head.h`.

## Integration Points
Acts as the fallback/default `cpu_ops` backend when SBI HSM is unavailable. The shared arrays are consumed directly by early boot assembly.

## Risks
- The scheme depends on hart IDs fitting inside `NR_CPUS`; discontiguous or large hart IDs are explicitly called out as a limitation.
- It provides only start semantics, not stop semantics, so hotplug support is weaker than the SBI backend.

## Test/Build Signals
- `CONFIG_RISCV_BOOT_SPINWAIT` governs whether the full backend is used by the build.
- Successful publication and consumption of the shared boot arrays is the runtime signal.
