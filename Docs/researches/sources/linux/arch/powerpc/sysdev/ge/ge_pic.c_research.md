# Research: sources/linux/arch/powerpc/sysdev/ge/ge_pic.c

## Purpose
Implements interrupt handling for a GE FPGA-based secondary PIC. The controller is modeled as a cascaded IRQ domain sitting behind a parent interrupt source.

## Important APIs/Data Structures
The externally visible routines are `gef_pic_init()` and `gef_pic_get_irq()`. Important private state includes the MMIO base `gef_pic_irq_reg_base`, the linear IRQ domain `gef_pic_irq_host`, the parent cascade IRQ, the raw spinlock, and the `irq_chip` implementation `gef_pic_chip`.

## Control Flow
`gef_pic_init()` ioremaps the controller, masks all CPU interrupt and MCP outputs, maps the parent interrupt from DT, creates a 32-entry linear domain, and installs `gef_pic_cascade()` as the chained handler. When the parent fires, `gef_pic_cascade()` calls `gef_pic_get_irq()`, which reads status and mask registers, finds the highest active bit, resolves it through the domain, and dispatches it with `generic_handle_irq()`. Per-IRQ mask/unmask callbacks directly toggle bits in the CPU0 mask register.

## Dependencies
Depends on OF address/IRQ parsing, generic IRQ domain support, PowerPC MMIO accessors, and the declaration in `ge_pic.h`.

## Integration Points
This driver integrates a board-local FPGA interrupt block into the Linux IRQ hierarchy. Child devices describe interrupts against this domain, while the board support package is expected to call `gef_pic_init()` with the corresponding OF node.

## Risks
The implementation always manipulates CPU0 mask registers and documents that the dual-output capability is effectively ignored. Acknowledgement is delegated to underlying devices, so a stuck source can repeatedly retrigger. Error handling around failed `of_iomap()` and domain creation is minimal.

## Test/Build Signals
Build is gated by `CONFIG_GE_FPGA` through the local Makefile. Runtime signals are successful parent IRQ mapping, chained-handler installation, and correct nested IRQ delivery from `gef_pic_get_irq()`.
