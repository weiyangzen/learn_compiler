# Research: sources/linux/drivers/net/ethernet/i825xx/ether1.h

## Purpose
This header defines the Acorn Ether1 hardware register map, private state, and Intel 82586 command/descriptor structures used by `ether1.c`.

## Important APIs and Data Structures
Register macros define the page register, control register, control bits, card RAM base, and IDPROM address. `struct ether1_priv` stores mapped base, TX/RX head/tail offsets, bus type, and reset flags. The file defines typed layouts for TDR, TX, TBD, RFD, RBD, NOP, multicast, station-address, config, SCB, ISCP, and SCP blocks. It also defines command opcodes, command flags, status bits, error bits, and configuration fields.

## Control Flow
There are no functions. `ether1.c` defines `__ETHER1_C` before including the header, enabling the private register and structure definitions. The C file then writes these structures into card RAM and decodes their status during interrupts.

## Dependencies
The header assumes Linux netdevice private data conventions and Acorn card register layout. Most definitions are gated behind `__ETHER1_C`, so external users do not get internal hardware structures.

## Integration Points
All Ether1 implementation code depends on this header for exact offsets and bit definitions. The command chain constants and descriptor layouts must match Intel 82586 hardware and the Ether1 board's paged memory arrangement.

## Risks
Structure layout is hardware ABI. C compiler padding would be harmful, but the typedefs use naturally sized fields and the C file writes explicit sizes. The header guard name is nonstandard mixed case. The `priv(dev)` macro assumes the correct netdev private type.

## Test/Build Signals
Build signals are successful `ether1.c` compilation on ARM Acorn. Runtime signals include correct command/status decoding, valid IDPROM MAC reads, and stable RX/TX ring traversal.
