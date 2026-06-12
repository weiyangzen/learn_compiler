# Research: sources/linux/arch/sparc/include/asm/irq_64.h

## Purpose
Defines the SPARC64 interrupt controller register bitfields, IRQ construction/allocation APIs, MSI helpers, and soft interrupt primitives.

## Important APIs/Data Structures
- IMAP/ICLR register-field macros and `NR_IRQS` set to 2048.
- Exported helpers: `irq_install_pre_handler`, `build_irq`, `sun4v_build_irq`, `sun4v_build_virq`, `sun4v_build_msi`, `sun4u_build_msi`, destroy helpers, `irq_alloc`, `irq_free`, and `fixup_irqs`.
- Inline soft interrupt helpers: `set_softint`, `clear_softint`, `get_softint`.
- Stack pointers for hardirq/softirq stacks and backtrace trigger hook.

## Control Flow
Platform code translates hardware interrupt sources into Linux IRQ numbers with the build/allocation helpers, then runtime code manipulates IMAP/ICLR state and soft interrupt registers. MSI setup is split by sun4v versus sun4u controller model.

## Dependencies
- Includes interrupt core headers plus `asm/pil.h` and `asm/ptrace.h`.
- Tied to low-level interrupt controller code and CPU register semantics.

## Integration Points
PCI/MSI setup, device interrupt bringup, cross-CPU diagnostics, and generic IRQ entry/exit flow on SPARC64 depend on this contract.

## Risks
Interrupt routing bugs are severe: wrong target ID, INO decoding, or ICLR semantics can lose or storm interrupts. The large logical IRQ space also means allocator invariants matter.

## Test/Build Signals
Build signals include SPARC64 IRQ core and PCI MSI code compiling cleanly. Runtime signals are successful device interrupts, MSI delivery, softirq behavior, and cross-CPU backtrace triggering.
