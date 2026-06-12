# Research: sources/linux/arch/mips/sibyte/common/sb_tbprof.c

## Purpose
Implements the SiByte trace-buffer profiler character device used to arm hardware sampling, collect ZBbus trace bundles, and expose them to userspace through open/read/ioctl style file operations.

## Important APIs/Data Structures
- struct sbprof_tb
- enum open_status
- function `arm_tb()` calling `__raw_writeq, IOADDR, __raw_readq`
- function `sbprof_tb_intr()` calling `pr_debug, __raw_writeq, IOADDR`
- function `sbprof_pc_intr()` calling `printk`
- function `sbprof_zbprof_start()` calling `xchg, pr_debug, request_irq`
- function `sbprof_zbprof_stop()` calling `pr_debug, wait_event_interruptible, free_irq`
- function `sbprof_tb_open()` calling `iminor, xchg, memset`
- function `sbprof_tb_release()` calling `iminor, mutex_lock, sbprof_zbprof_stop`
- function `sbprof_tb_read()` calling `access_ok, mutex_lock, __copy_to_user`

## Control Flow
- Top-level execution visible in this file follows the function order: `arm_tb()` -> `__raw_writeq, IOADDR, __raw_readq, V_SPC_CFG_SRC1`; `sbprof_tb_intr()` -> `pr_debug, __raw_writeq, IOADDR, __volatile__`; `sbprof_pc_intr()` -> `printk`; `sbprof_zbprof_start()` -> `xchg, pr_debug, request_irq, __raw_readq`; `sbprof_zbprof_stop()` -> `pr_debug, wait_event_interruptible, free_irq`; `sbprof_tb_open()` -> `iminor, xchg, memset, vzalloc`; `sbprof_tb_release()` -> `iminor, mutex_lock, sbprof_zbprof_stop, vfree`.
- Registration hooks connect the file into boot/runtime via `module_init(sbprof_tb_init)`; `module_exit(sbprof_tb_cleanup)`.

## Dependencies
- Included headers: `linux/device.h`, `linux/module.h`, `linux/kernel.h`, `linux/types.h`, `linux/init.h`, `linux/interrupt.h`, `linux/sched.h`, `linux/vmalloc.h`, `linux/fs.h`, `linux/errno.h`.
- Subsystem dependencies are visible through calls such as `__raw_writeq`, `__raw_readq`, `request_irq`.

## Integration Points
- Kernel hook: `module_init(sbprof_tb_init)`.
- Kernel hook: `module_exit(sbprof_tb_cleanup)`.
- Registers IRQ handlers with the generic IRQ core.
- Creates a userspace-visible character-device ABI.
- Creates a device node/class-visible instance.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
- The module/driver path exposes load/unload behavior as an additional validation signal beyond compile success.
