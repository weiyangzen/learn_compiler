# Research: sources/linux/include/linux/irqhandler.h

## Purpose
This header defines the high-level IRQ flow-handler function type.

## Important APIs and Data Structures
It forward-declares `struct irq_desc` and typedefs `irq_flow_handler_t` as a function pointer taking `struct irq_desc *`.

## Control Flow
IRQ descriptors store an `irq_flow_handler_t` in `desc->handle_irq`; generic IRQ dispatch invokes it to run level, edge, fasteoi, percpu, nested, or custom flow logic.

## Dependencies
The file has no heavy dependencies and intentionally only needs the `irq_desc` forward declaration.

## Integration Points
It is included by IRQ descriptor, IRQ domain, irqchip, and generic IRQ setup code.

## Risks
The type hides no return value, so flow handlers must signal outcomes through descriptor/action state rather than function return. Handlers must match IRQ core locking and context expectations.

## Test/Build Signals
Build coverage comes from all IRQ flow handlers. Runtime signals include correct dispatch through installed descriptor handlers and no crashes from mismatched handler signatures.
