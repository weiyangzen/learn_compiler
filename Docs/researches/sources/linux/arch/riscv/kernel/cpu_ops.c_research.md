# Research: sources/linux/arch/riscv/kernel/cpu_ops.c

## Purpose
Selects the architecture CPU operations backend used for secondary CPU bring-up and hotplug stop operations.

## Important APIs/Data Structures
- Global pointer `const struct cpu_operations *cpu_ops __ro_after_init`.
- `cpu_set_ops()` chooses between the default spinwait backend and the SBI HSM backend.
- References `cpu_ops_sbi` and, when spinwait boot is disabled, provides a stub `cpu_ops_spinwait`.

## Control Flow
The file initializes `cpu_ops` to the spinwait backend. During early setup, `cpu_set_ops()` probes the SBI HSM extension; if present, it logs detection and switches `cpu_ops` to `cpu_ops_sbi`.

## Dependencies
Uses SBI extension probing, the architecture CPU operations interface, and basic init/OF/SMP infrastructure.

## Integration Points
Every secondary CPU start and hotplug stop path in this subset consults `cpu_ops`, so this file is the backend selector for `cpu-hotplug.c`, boot code, and SMP bring-up.

## Risks
- Backend selection is global and early; incorrect probing leaves the kernel committed to an unsuitable bring-up method.
- The spinwait fallback may be present as a stub with `.cpu_start = NULL`, depending on config.

## Test/Build Signals
- `__ro_after_init` indicates the backend should not change after early setup.
- Boot logs reporting `SBI HSM extension detected` confirm the SBI path was selected.
