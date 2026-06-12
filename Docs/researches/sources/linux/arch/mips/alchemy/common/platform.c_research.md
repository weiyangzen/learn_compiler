# Research: sources/linux/arch/mips/alchemy/common/platform.c

## Purpose
This file registers generic on-chip platform devices for Alchemy SoCs. It covers UARTs, USB host controllers, and Ethernet MACs shared across boards, leaving board files to add only the extra peripherals and policy they need.

## Important APIs/Data Structures
Important entry points are `alchemy_setup_uarts()`, `alchemy_setup_usb()`, `alchemy_setup_macs()`, `au1xxx_override_eth_cfg()`, and the `arch_initcall` `au1xxx_platform_init()`.
Key structures include per-CPU `plat_serial8250_port` tables, USB `platform_device` resource templates with `usb_ehci_pdata` and `usb_ohci_pdata`, and MAC resource arrays plus `au1000_eth_platform_data`.

## Control Flow
`au1xxx_platform_init()` detects CPU type and then registers common peripherals in three stages. UART setup obtains the peripheral clock, duplicates the CPU-specific UART table, fills `uartclk`, runs `au_platform_setup()` per port, and registers a `serial8250` device. USB setup allocates resource arrays dynamically and registers OHCI everywhere, EHCI on Au1200/Au1300, and a second OHCI controller on Au1300. MAC setup clones per-CPU resource tables, optionally imports a MAC address from `prom_get_ethernet_addr()`, applies any board override from `au1xxx_override_eth_cfg()`, and registers one or two `au1000-eth` devices.

## Dependencies
It depends on common clock registration, the generic serial8250 platform driver, USB platform HCD drivers, the Alchemy Ethernet driver, PROM environment parsing, and board-provided CPU type and pin-function state.

## Integration Points
Board files rely on this layer for the standard SoC devices and can override MAC policy before registration. PROM-provided Ethernet addresses flow into the MAC platform data here. Clock names from `clock.c` are consumed directly during UART setup.

## Risks
The code allocates platform resources dynamically and logs failures without much recovery, so partial platform registration is possible. The second-MAC registration is conditioned on a pin-function bit, making board pinmux state part of the device-discovery contract.

## Test/Build Signals
This code runs at `arch_initcall` time, so working UART registration usually shows up very early. Successful boot should expose `serial8250`, USB HCD platform devices, and `au1000-eth` devices consistent with the detected CPU type.
