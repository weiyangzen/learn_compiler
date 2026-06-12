# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_int.h

## Purpose
This header defines the SB1250 interrupt-source numbering scheme, corresponding bit masks, processor interrupt-map destinations, and HyperTransport/LDT interrupt-message encodings. It is the symbolic layer that turns raw interrupt lines into named platform events.

## Important APIs/Data Structures
The core API families are:
- `K_INT_*` source numbers for timers, SMBus, UART, serial, PCMCIA, ECC, MACs, data mover channels, mailboxes, GPIOs, LDT events, and PCI interrupts.
- `M_INT_*` bit masks derived from those source numbers.
- `K_INT_MAP_*` destination selectors for CPU interrupt pins and special NMI/debug routes.
- `V_INT_LDT_*`/`G_INT_LDT_*` fields for formatting LDT interrupt-set register values.
- `M_LDTVECT_*` vector-format constants.

The data structure is effectively a fixed 64-source interrupt map described by integer constants.

## Control Flow
The runtime pattern implied by this header is:
1. Identify an interrupt source by its `K_INT_*` number.
2. Convert it to a bit mask with the corresponding `M_INT_*` symbol when programming mapper or mask registers.
3. Route or encode the interrupt using the processor map constants or LDT formatting fields.

Compile-time flow appears in the form of feature-gated extra sources such as cycle counters and second MAC-channel interrupts.

## Dependencies
The only direct dependency is `asm/sibyte/sb1250_defs.h`, which supplies bitfield and mask helpers.

## Integration Points
This header integrates with:
- IRQ mask/unmask function prototypes from `sb1250.h`.
- Board headers such as `bigsur.h`, which derive board-specific interrupt numbers from GPIO base sources.
- LDT/HT code that needs to encode interrupt messages consistently with the platform interrupt mapper.

It is the naming layer used by both generic platform code and board-specific glue.

## Risks
- The numbering is fixed and low-level; an off-by-one error here routes the wrong interrupt.
- Feature-gated sources mean not every build exposes the same highest-numbered interrupts.
- This header covers the SB1250 64-source model; code must not assume it fully describes BCM1480’s expanded interrupt space.

## Test/Build Signals
Useful signals are:
- Clean compile of interrupt-controller code and board headers that derive GPIO-based interrupt numbers.
- Coverage for feature masks that add cycle-counter or secondary MAC-channel sources.
- Runtime validation that mask programming and source-to-vector routing match the documented numbering.
