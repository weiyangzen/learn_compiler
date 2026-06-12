# Research: sources/linux/arch/mips/include/asm/smp-ops.h

## Purpose
This header defines the platform-SMP operations table for MIPS and the registration helpers that let a specific SMP implementation plug into generic architecture code.

## Important APIs/Data Structures
The central data structure is `struct plat_smp_ops`, a vtable containing IPI send hooks, secondary CPU init/boot hooks, setup/preparation hooks, and optional hotplug and kexec hooks. The file declares `register_smp_ops`, exposes `plat_smp_setup`, and offers registration helpers for UP emulation (`register_up_smp_ops`), VPE/MT SMP (`register_vsmp_smp_ops`), and CPS SMP (`register_cps_smp_ops`).

## Control Flow
Runtime dispatch is entirely through the `mp_ops` function pointers once an implementation registers itself. Compile-time control flow is extensive: if `CONFIG_SMP` is disabled, registration becomes a no-op and `plat_smp_setup()` does nothing; if `CONFIG_SMP_UP`, `CONFIG_MIPS_MT_SMP`, or `CONFIG_MIPS_CPS` are absent, the corresponding helper returns `-ENODEV`. `register_vsmp_smp_ops()` also gates on `cpu_has_mipsmt` at runtime.

## Dependencies
The header depends on `<linux/errno.h>`, `<linux/cpumask.h>` under SMP builds, and on external definitions of `struct task_struct`, `cpu_has_mipsmt`, and the concrete ops tables such as `up_smp_ops` or `vsmp_smp_ops`. It also relies on a private `mp_ops` pointer defined elsewhere.

## Integration Points
This is the main handoff point between generic MIPS SMP code and platform-specific implementations. Boot code chooses one registration helper or calls `register_smp_ops` directly, after which other architecture code sends IPIs and boots CPUs through the registered table.

## Risks
The function-pointer table is only as complete as the registered implementation; missing hooks become fatal if generic code assumes they exist. The private `mp_ops` indirection means misregistration affects the whole architecture. Compile-time fallbacks returning `-ENODEV` are safe, but they can hide configuration mistakes until boot-time CPU bring-up fails.

## Test/Build Signals
Build signal: successful compilation in SMP, UP, MIPS MT, and CPS configuration combinations. Runtime signals are correct platform registration, successful secondary CPU bring-up, working IPI delivery, and valid hotplug/kexec behavior where those hooks are enabled.
