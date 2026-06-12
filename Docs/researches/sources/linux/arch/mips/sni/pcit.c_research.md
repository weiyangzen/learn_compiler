# Research: sources/linux/arch/mips/sni/pcit.c

## Purpose
Provides C implementation logic for `sources/linux/arch/mips/sni/pcit.c`, centered on `PORT` and the other file-local entry points that connect architecture code to Linux subsystems.

## Important APIs/Data Structures
- function `PORT()`
- function `sni_pcit_resource_init()` calling `ARRAY_SIZE, request_resource`
- function `enable_pcit_irq()`
- function `disable_pcit_irq()`
- function `pcit_hwint1()` calling `clear_c0_status, ffs, likely`
- function `pcit_hwint0()` calling `clear_c0_status, ffs, likely`
- function `sni_pcit_hwint()` calling `read_c0_cause, read_c0_status, pcit_hwint1`
- macro `PORT`

## Control Flow
- Top-level execution visible in this file follows the function order: `PORT()`; `PORT()`; `sni_pcit_resource_init()` -> `ARRAY_SIZE, request_resource`; `enable_pcit_irq()`; `disable_pcit_irq()`; `pcit_hwint1()` -> `clear_c0_status, ffs, likely, do_IRQ`; `pcit_hwint0()` -> `clear_c0_status, ffs, likely, do_IRQ`.
- Registration hooks connect the file into boot/runtime via `device_initcall(snirm_pcit_setup_devinit)`.

## Dependencies
- Included headers: `linux/init.h`, `linux/interrupt.h`, `linux/irq.h`, `linux/pci.h`, `linux/serial_8250.h`, `asm/sni.h`, `asm/time.h`, `asm/irq_cpu.h`.
- Externally supplied symbols referenced directly here include `struct pci_ops sni_pcit_ops`.
- Subsystem dependencies are visible through calls such as `irq_set_chip_and_handler`, `request_irq`, `register_pci_controller`, `platform_device_register`.

## Integration Points
- Kernel hook: `device_initcall(snirm_pcit_setup_devinit)`.
- Registers IRQ handlers with the generic IRQ core.
- Binds hardware IRQ lines to Linux irq_chip/handler pairs.
- Publishes platform devices for later driver binding.
- Registers a PCI host bridge/controller with the MIPS PCI core.

## Risks
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
