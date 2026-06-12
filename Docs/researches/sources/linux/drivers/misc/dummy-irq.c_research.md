# Research: sources/linux/drivers/misc/dummy-irq.c

## Purpose
This small module registers a shared dummy interrupt handler for a user-specified IRQ, mainly to help debug systems where spurious interrupts occur on an otherwise disabled vector.

## Important APIs/data structures
The key module parameter is `irq`, declared with `module_param_hw(irq, uint, irq, 0444)`. Runtime entry points are `dummy_irq_init()`, `dummy_irq_exit()`, and the IRQ handler `dummy_interrupt()`.

## Control flow
Module init rejects missing IRQ values, then calls `request_irq()` with `IRQF_SHARED`, handler name `"dummy_irq"`, and `&irq` as the device cookie. The handler logs the first interrupt it sees and returns `IRQ_NONE`, allowing normal shared-IRQ diagnostics. Module exit frees the IRQ with the same cookie.

## Dependencies
The file depends on Linux module, IRQ, and interrupt APIs. It does not bind to hardware through bus matching; it is controlled solely by module loading and the `irq=N` parameter.

## Integration points
Integration is manual: users load the module with a target IRQ number. The kernel interrupt subsystem invokes the handler on that IRQ, and the module logs diagnostic messages through printk.

## Risks
Registering a shared handler on an active IRQ can add noise and should be limited to debugging. The handler returns `IRQ_NONE`, so it does not claim interrupts and can contribute to spurious interrupt accounting. Passing the wrong IRQ can confuse diagnosis.

## Test/build signals
Build signals include `module_init()`, `module_exit()`, and the `irq` module parameter. Runtime signals are init messages for successful registration, a one-time interrupt-occurrence log, and a clean unload message.
