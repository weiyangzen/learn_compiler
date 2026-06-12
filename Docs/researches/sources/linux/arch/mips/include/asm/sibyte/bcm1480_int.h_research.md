# Research: sources/linux/arch/mips/include/asm/sibyte/bcm1480_int.h

## Purpose
This header defines the interrupt-mapper namespace for Broadcom Sibyte BCM1480-class systems. It names interrupt sources, provides bit-mask constructors, and defines target interrupt-map slots.

## Important APIs/Data Structures
Important definitions include `K_BCM1480_INT_SOURCES`, source-number macros like `K_BCM1480_INT_TIMER_0`, `K_BCM1480_INT_MAC_0`, and `K_BCM1480_INT_UART_0`, mask helpers `_BCM1480_INT_MASK`, `_BCM1480_INT_MASK1`, `_BCM1480_INT_OFFSET`, concrete masks such as `M_BCM1480_INT_TIMER_0`, and interrupt mapping constants `K_BCM1480_INT_MAP_I0` through `K_BCM1480_INT_MAP_DINT`. The file also begins defining register-field helpers such as `S_BCM1480_INT_HT_INTMSG`.

## Control Flow
The header is declarative but supports a clear hardware-programming flow: software picks a numbered interrupt source, derives the corresponding mask or offset, and programs the BCM1480 interrupt mapper to route that source to one of the processor interrupt pins or special destinations.

## Dependencies
It depends on `asm/sibyte/sb1250_defs.h` for generic bitfield-construction macros like `_SB_MAKEMASK` and `_SB_MAKEVALUE`.

## Integration Points
Sibyte platform interrupt-controller code, timer setup, MAC/PCI/UART interrupt routing, and mailbox/IPI management all rely on this naming and masking scheme.

## Risks
The high/low split is easy to misunderstand: the logical 128-bit register space is implemented as two 64-bit registers with the low half at a higher address. Code that assumes a simple linear 64-bit layout could route or acknowledge the wrong source.

## Test/Build Signals
Build signals include successful use by Sibyte interrupt-controller code. Runtime signals would include correctly routed device interrupts, working timer and mailbox interrupts, and sane handling of cascade behavior between the high and low halves.
