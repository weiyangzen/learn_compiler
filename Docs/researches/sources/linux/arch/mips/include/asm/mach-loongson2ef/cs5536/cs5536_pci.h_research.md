# Research: sources/linux/arch/mips/include/asm/mach-loongson2ef/cs5536/cs5536_pci.h

## Purpose
Declares machine-specific service entry points without implementing them here. The header defines the public contract for platform timer, reset, or firmware helpers supplied elsewhere in the architecture code.

## Important APIs/Data Structures
Declared or inline entry points: `cs5536_pci_conf_write4()`, `cs5536_pci_conf_read4()`, `pci_ehci_write_reg()`, `pci_ehci_read_reg()`, `pci_ide_write_reg()`, `pci_ide_read_reg()`, `pci_acc_write_reg()`, `pci_acc_read_reg()`, `pci_ohci_write_reg()`, `pci_ohci_read_reg()`.
Representative macros/constants: `_CS5536_PCI_H`, `CS5536_ACC_INTR`, `CS5536_IDE_INTR`, `CS5536_USB_INTR`, `CS5536_MFGPT_INTR`, `CS5536_UART1_INTR`, `CS5536_UART2_INTR`, `PCI_BUS_CS5536`, `PCI_IDSEL_CS5536`, `CFG_PCI_VENDOR_ID`, `CS5536_VENDOR_ID`, `CS5536_ISA_DEVICE_ID`.
Direct dependencies pulled in by the header: `linux/init.h`, `linux/types.h`, `linux/pci_regs.h`.

## Control Flow
The runtime control flow lives in implementation files; this header documents the callable entry points and expected sequencing between registration, configuration, enablement, and teardown operations.

## Dependencies
Depends on matching implementations in platform source files and on any included type definitions used in the function signatures.

## Integration Points
Integration points are board setup code, platform devices, or drivers that invoke these services during initialization and shutdown.

## Risks
Prototype drift between declaration and implementation can cause subtle ABI or calling-convention bugs. Call ordering also matters when APIs represent stateful platform services such as timers or reset lines.

## Test/Build Signals
Build signal is clean linkage against the corresponding object files. Runtime signals come from the platform service behaving correctly when exercised by init code or drivers.
