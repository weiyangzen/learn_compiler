# Research: sources/linux/drivers/tty/hvc/Kconfig

## Purpose
This Kconfig file defines the hypervisor virtual console configuration menu. It provides common HVC infrastructure symbols and selects backend console drivers for PowerPC pSeries/PowerNV/RTAS, s390 z/VM IUCV, Xen, ARM/ARM64 JTAG DCC, RISC-V SBI, udbg bring-up console, and IBM Hypervisor Virtual Console Server support.

## Important APIs and Data Structures
This file does not define C APIs; the important interfaces are Kconfig symbols. Core symbols are `HVC_DRIVER` and `HVC_IRQ`. Backend symbols include `HVC_CONSOLE`, `HVC_OLD_HVSI`, `HVC_OPAL`, `HVC_RTAS`, `HVC_IUCV`, `HVC_XEN`, `HVC_XEN_FRONTEND`, `HVC_UDBG`, `HVC_DCC`, `HVC_DCC_SERIALIZE_SMP`, `HVC_RISCV_SBI`, and `HVCS`.

## Control Flow
Backends select `HVC_DRIVER` when they need the generic HVC console layer. Some backends also select `HVC_IRQ` for interrupt-driven operation. Defaults are architecture-specific: for example OPAL defaults on PowerNV, IUCV defaults on s390 with networking, and Xen HVC defaults when Xen is present. `HVCS` is a tristate server-side driver that depends on pSeries and HVC console support.

## Dependencies
Dependencies constrain options to suitable architectures or platforms: `PPC_PSERIES`, `PPC_POWERNV`, `PPC_RTAS`, `S390 && NET`, `XEN`, `PPC`, `ARM || ARM64`, `RISCV_SBI && NONPORTABLE`, and `PPC_PSERIES && HVC_CONSOLE`. Some options select other subsystems, such as `IUCV`, `XEN_XENBUS_FRONTEND`, and `SERIAL_CORE_CONSOLE`.

## Integration Points
Symbols here drive `drivers/tty/hvc/Makefile` object selection. `HVC_DRIVER` controls `hvc_console.o`, `HVC_IRQ` controls `hvc_irq.o`, and backend symbols select implementation objects such as `hvc_vio.o`, `hvc_opal.o`, `hvc_xen.o`, `hvc_iucv.o`, and `hvcs.o`. This file is sourced from `drivers/tty/Kconfig` inside the main `TTY` block, so these consoles are only presented when TTY support is enabled.

## Risks
HVC options are platform-sensitive; enabling a backend outside its intended environment could produce unusable consoles or conflicts with real serial/console drivers. `HVC_UDBG` and `HVC_RISCV_SBI` are explicitly bring-up or nonportable paths and should not be treated as general production consoles. SMP DCC serialization intentionally restricts output to CPU 0 and may affect CPU hotplug or normal SMP behavior.

## Test/Build Signals
Build signals include Kconfig selecting `HVC_DRIVER` and compiling the matching backend objects. Runtime signals include hypervisor console devices appearing on supported platforms, printk output through the selected backend, secondary Xen consoles when `HVC_XEN_FRONTEND` is enabled, and HVCS module availability when `CONFIG_HVCS=m`.
