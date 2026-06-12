# Research: sources/linux/arch/powerpc/sysdev/ipic.h

## Purpose
Defines the private IPIC controller structures and constants used internally by `ipic.c`.

## Important APIs/Data Structures
The key structures are `struct ipic`, which stores the MMIO register base and IRQ domain, and `struct ipic_info`, which describes per-source register offsets, bit positions, and priority encoding. The header also defines constants such as `NR_IPIC_INTS`, external IRQ numbers, priority defaults, and several control-register bit masks.

## Control Flow
There is no executable flow in the header. Its table/structure layout directly shapes how `ipic.c` computes register offsets and source semantics.

## Dependencies
Depends on `asm/ipic.h` for register offset definitions and on kernel type declarations for IRQ-domain pointers and MMIO types.

## Integration Points
The header is intentionally private to the sysdev IPIC implementation. It supplies the metadata contract that `ipic.c` uses to translate Linux IRQ operations into MMIO register manipulation.

## Risks
Because `ipic.c` depends on these definitions for every mask/ack/type operation, mistakes here become systemic runtime bugs. The values are hardware-specific and not self-validating.

## Test/Build Signals
Build success and correct operation of `ipic.c` are the only signals. There are no independent tests or generated outputs in this header.
