# Research: sources/linux/arch/riscv/kernel/sys_hwprobe.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/sys_hwprobe.c`. The hwprobe interface, for allowing userspace to probe to see which features are supported by the hardware.  See Documentation/arch/riscv/hwprobe.rst for more details.

## Important APIs/Data Structures
Top-level routines include `for_each_cpu`, `hwprobe_isa_ext0`, `for_each_cpu`, `hwprobe_isa_ext1`, `for_each_cpu`, `hwprobe_ext0_has`, `hwprobe_misaligned`, `for_each_cpu`. Important type declarations include `struct riscv_isainfo *isainfo = &hart_isa[cpu];`; `struct riscv_isainfo *isainfo = &hart_isa[cpu];`; `struct riscv_hwprobe pair;`; `struct riscv_hwprobe pair;`; `struct riscv_hwprobe pair, tmp;`; `struct vdso_arch_data *avd = vdso_k_arch_data;`.

## Control Flow
Top-level flow is organized around `for_each_cpu`, `hwprobe_isa_ext0`, `for_each_cpu`, with the remaining helpers covering subordinate paths and validation steps. Switch-based dispatch selects behavior from enumerated causes, instruction classes, feature keys, or restart cases. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result. User-context paths validate and stage data before writing back into live task or register state.

## Dependencies
Primary headers: `<linux/syscalls.h>`, `<linux/completion.h>`, `<linux/atomic.h>`, `<linux/once.h>`, `<asm/cacheflush.h>`, `<asm/cpufeature.h>`, `<asm/hwprobe.h>`, `<asm/processor.h>`, `<asm/delay.h>`, `<asm/sbi.h>`, ....

## Integration Points
Registration or externally visible hooks include `void riscv_hwprobe_register_async_probe(void)`; `arch_initcall_sync(init_hwprobe_vdso_data);`; `SYSCALL_DEFINE5(riscv_hwprobe, struct riscv_hwprobe __user *, pairs,`. Within the allowed subset, `for_each_cpu` is referenced by `sbi.c`, `unaligned_access_speed.c`; `for_each_cpu` is referenced by `sbi.c`, `unaligned_access_speed.c`; `for_each_cpu` is referenced by `sbi.c`, `unaligned_access_speed.c`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Firmware interface assumptions are fragile; wrong SBI versioning or hart mappings can produce silent partial failures across CPUs.

## Test/Build Signals
Runtime exposure is visible through hooks such as `arch_initcall_sync(init_hwprobe_vdso_data);`; `SYSCALL_DEFINE5(riscv_hwprobe, struct riscv_hwprobe __user *, pairs,`.
