# Research: sources/linux/arch/mips/include/asm/mach-au1x00/au1xxx_eth.h

## Purpose
This header supplies platform-specific Ethernet PHY configuration for the Au1xxx MAC driver. It lets board code override PHY discovery, IRQ wiring, bus identity, and MAC address assignment.

## Important APIs/Data Structures
The main data structure is `struct au1000_eth_platform_data` with PHY search flags, explicit PHY address/bus/IRQ fields, and a 6-byte MAC address. The main API is `au1xxx_override_eth_cfg(unsigned port, struct au1000_eth_platform_data *eth_data)`.

## Control Flow
Board or machine code populates `au1000_eth_platform_data`, optionally calls the override helper, and then MAC driver probe uses the resulting PHY configuration to decide whether to scan, bind a fixed PHY address, or apply board-specific routing assumptions.

## Dependencies
This header is self-contained and relies on consumers to provide the actual MAC driver and registration path. The override API is declared `__init`, so it is intended for early platform setup.

## Integration Points
It integrates board EEPROM/NVRAM or hardcoded wiring information into the Ethernet probe path. It is the main handoff between board support code and the Au1xxx MAC driver’s PHY management logic.

## Risks
The semantics of the boolean fields are compact and somewhat implicit, so conflicting combinations are possible. MAC address and PHY routing mistakes will compile cleanly but lead to nonfunctional networking or link detection issues.

## Test/Build Signals
Build signals are limited to successful visibility of the override function. Runtime validation is correct PHY attachment, expected link interrupts, and proper MAC-address presentation on each configured port.
