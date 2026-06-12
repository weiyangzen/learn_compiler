# Research: sources/linux/include/linux/irqchip/riscv-aplic.h

## Purpose
This header defines RISC-V APLIC register offsets, source modes, MSI target encoding, interrupt pending/enable registers, and IDC claim/delivery register layout.

## Important APIs and Data Structures
Important macros include APLIC domain config bits, source config mode values, MSI config address fields, pending/enable set/clear offsets, target fields for hart/guest/priority/EIID, IDC offsets, and maximum IDC/source constants.

## Control Flow
APLIC irqchip code configures a domain, programs each interrupt source mode, routes targets either to IDC delivery or MSI generation, manages pending/enabled bits, and claims top pending interrupts through IDC registers.

## Dependencies
The header depends on `linux/bitops.h` and `CONFIG_RISCV_M_MODE` to choose machine or supervisor MSI config registers.

## Integration Points
It integrates RISC-V wired interrupt sources with the generic IRQ subsystem and, in MSI mode, with IMSIC-style message-signaled interrupt delivery.

## Risks
APLIC bitfields encode physical routing; wrong hart/guest index extraction or endianness setup can deliver interrupts to the wrong target or not at all.

## Test/Build Signals
Tests should cover direct and MSI delivery modes, edge and level source modes, pending/enable manipulation, IDC claim flow, and M-mode versus S-mode register selection.
