# Research: sources/linux/include/linux/irqbypass.h

## Purpose
This header declares the IRQ bypass manager, which pairs interrupt producers and consumers via a shared `eventfd_ctx` so interrupt delivery can be offloaded or bypass host handling, commonly for virtualization.

## Important APIs and Data Structures
`struct irq_bypass_producer` describes an IRQ source with an eventfd, optional connected consumer, IRQ number, and add/delete/stop/start callbacks. `struct irq_bypass_consumer` describes the sink with symmetric producer callbacks. APIs are `irq_bypass_register_producer()`, `irq_bypass_unregister_producer()`, `irq_bypass_register_consumer()`, and `irq_bypass_unregister_consumer()`.

## Control Flow
Producers and consumers register independently. When their eventfd matches, the manager stops both sides, calls add callbacks to connect them, then starts both sides. Unregistration repeats the sequence with delete callbacks.

## Dependencies
The header depends on list infrastructure and the eventfd context type. It is configuration-neutral at the declaration level.

## Integration Points
It integrates physical IRQ producers, KVM or other hypervisor consumers, and eventfd-based signaling used by device assignment and interrupt offload paths.

## Risks
The comment states eventfds must be unique and 1:N pairings are unsupported. Stop/start callbacks must quiesce hardware and virtualization state correctly or interrupts can be lost during pairing changes.

## Test/Build Signals
Tests should cover producer-before-consumer and consumer-before-producer registration, mismatch cases, duplicate eventfd rejection, add/delete callback failures, and clean unregistration.
