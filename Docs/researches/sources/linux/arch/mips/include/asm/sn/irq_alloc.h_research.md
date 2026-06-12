# Research: sources/linux/arch/mips/include/asm/sn/irq_alloc.h

## Purpose
This header defines the minimal SGI SN IRQ-allocation descriptor used to carry controller-local information when assigning interrupts.

## Important APIs/Data Structures
The sole data structure is `struct irq_alloc_info`, containing a controller pointer `ctrl`, a target `nasid`, and a pin number. There are no functions or macros beyond the include guard.

## Control Flow
There is no control flow in the header. The structure implies a simple allocation flow in which caller code packages the interrupt-controller context, destination node, and pin identity before passing that bundle into allocation logic elsewhere.

## Dependencies
The file does not include a type header itself, so it relies on `nasid_t` already being visible at inclusion sites. That makes it intentionally lightweight but also context-sensitive.

## Integration Points
SGI SN interrupt-controller code can use this structure as a compact contract between generic allocation call sites and platform-specific IRQ routing logic. The presence of both a controller pointer and NASID suggests it bridges logical IRQ allocation with hub or bridge-local physical wiring.

## Risks
The absence of direct includes means misuse can fail depending on include order. The untyped `void *ctrl` also shifts type safety to callers and callees, so mismatched controller expectations would compile but fail at runtime.

## Test/Build Signals
Build signal: successful inclusion in SGI SN interrupt allocation code with the proper topology headers already present. Runtime validation would be correct interrupt routing to the intended controller, node, and pin.
