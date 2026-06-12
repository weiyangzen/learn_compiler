# Research: sources/linux/arch/mips/txx9/generic/pci.c

## Purpose
Provides C implementation logic for `sources/linux/arch/mips/txx9/generic/pci.c`, centered on `early_read_config_word` and the other file-local entry points that connect architecture code to Linux subsystems.

## Important APIs/Data Structures
- function `early_read_config_word()` calling `pci_bus_read_config_word`
- function `txx9_pci66_check()` calling `mdelay, pr_info, PCI_FUNC`
- function `txx9_arch_pci_init()`
- function `i8259_interrupt()` calling `i8259_irq, unlikely, generic_handle_irq`
- function `txx9_i8259_irq_setup()` calling `init_i8259_irqs, request_irq, cascade`
- function `quirk_slc90e66_bridge()` calling `pcibios_map_irq, PCI_SLOT, txx9_i8259_irq_setup`
- function `quirk_slc90e66_ide()` calling `pci_write_config_byte, pci_read_config_byte, pr_info`
- function `tc35815_fixup()` calling `dev_info`
- macro `PCI_DEVICE_ID_EFAR_SLC90E66_0`

## Control Flow
- Top-level execution visible in this file follows the function order: `early_read_config_word()` -> `pci_bus_read_config_word`; `txx9_pci66_check()` -> `mdelay, pr_info, PCI_FUNC, early_read_config_word`; `txx9_arch_pci_init()`; `i8259_interrupt()` -> `i8259_irq, unlikely, generic_handle_irq`; `txx9_i8259_irq_setup()` -> `init_i8259_irqs, request_irq, cascade, pr_info`; `quirk_slc90e66_bridge()` -> `pcibios_map_irq, PCI_SLOT, txx9_i8259_irq_setup, pci_read_config_byte`; `quirk_slc90e66_ide()` -> `pci_write_config_byte, pci_read_config_byte, pr_info, pci_name`.
- Registration hooks connect the file into boot/runtime via `arch_initcall(txx9_arch_pci_init)`.

## Dependencies
- Included headers: `linux/delay.h`, `linux/jiffies.h`, `linux/io.h`, `asm/txx9/generic.h`, `asm/txx9/pci.h`, `linux/interrupt.h`, `linux/slab.h`, `asm/i8259.h`, `asm/txx9/smsc_fdc37m81x.h`.
- Subsystem dependencies are visible through calls such as `register_pci_controller`, `request_irq`, `panic`.

## Integration Points
- Kernel hook: `arch_initcall(txx9_arch_pci_init)`.
- Registers IRQ handlers with the generic IRQ core.
- Registers a PCI host bridge/controller with the MIPS PCI core.

## Risks
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- The file participates in boot-time execution through initcall hooks, so successful early boot on the target platform is a key integration signal.
