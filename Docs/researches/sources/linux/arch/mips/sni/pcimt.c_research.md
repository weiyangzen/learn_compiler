# Research: sources/linux/arch/mips/sni/pcimt.c

## Purpose
Provides C implementation logic for `sources/linux/arch/mips/sni/pcimt.c`, centered on `sni_pcimt_sc_init` and the other file-local entry points that connect architecture code to Linux subsystems.

## Important APIs/Data Structures
- function `sni_pcimt_sc_init()` calling `printk`
- function `sni_pcimt_detect()` calling `sprintf, printk`
- function `PORT()`
- function `sni_pcimt_resource_init()` calling `ARRAY_SIZE, request_resource`
- function `enable_pcimt_irq()`
- function `disable_pcimt_irq()`
- function `pcimt_hwint0()` calling `panic`
- function `pcimt_hwint1()` calling `i8259_irq, unlikely, do_IRQ`
- macro `cacheconf`
- macro `invspace`

## Control Flow
- Top-level execution visible in this file follows the function order: `sni_pcimt_sc_init()` -> `printk`; `sni_pcimt_detect()` -> `sprintf, printk`; `PORT()`; `sni_pcimt_resource_init()` -> `ARRAY_SIZE, request_resource`; `enable_pcimt_irq()`; `disable_pcimt_irq()`; `pcimt_hwint0()` -> `panic`.
- Registration hooks connect the file into boot/runtime via `device_initcall(snirm_pcimt_setup_devinit)`.

## Dependencies
- Included headers: `linux/init.h`, `linux/interrupt.h`, `linux/irq.h`, `linux/pci.h`, `linux/serial_8250.h`, `asm/sni.h`, `asm/time.h`, `asm/i8259.h`, `asm/irq_cpu.h`.
- Externally supplied symbols referenced directly here include `struct pci_ops sni_pcimt_ops`.
- Subsystem dependencies are visible through calls such as `panic`, `irq_set_chip_and_handler`, `register_pci_controller`, `platform_device_register`.

## Integration Points
- Kernel hook: `device_initcall(snirm_pcimt_setup_devinit)`.
- Binds hardware IRQ lines to Linux irq_chip/handler pairs.
- Publishes platform devices for later driver binding.
- Registers a PCI host bridge/controller with the MIPS PCI core.

## Risks
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.
- Failure handling is coarse-grained in places, often escalating directly to restart, panic, or permanent halt rather than staged recovery.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
