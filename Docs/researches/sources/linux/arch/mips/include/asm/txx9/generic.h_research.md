# Research: sources/linux/arch/mips/include/asm/txx9/generic.h

## Purpose
Collects the common TXx9 SoC/board bring-up hooks and shared resource helpers. It defines the board-vector abstraction and the signatures for serial, watchdog, SPI, flash, LED, Ethernet address, and SRAM/ACLC setup paths.

## Important APIs/Data Structures
Callable surface: `txx9_reg_res_init`, `early_serial_txx9_setup`, `txx9_wdt_init`, `txx9_wdt_now`, `txx9_spi_init`, `txx9_ethaddr_init`, `txx9_sio_init`, `txx9_sio_putchar_init`, `txx9_physmap_flash_init`, `txx9_iocled_init`. Key structs: `struct resource`, `struct uart_port`, `struct pci_dev`, `struct txx9_board_vec`, `struct physmap_flash_data`. Prominent macros/constants: `TXX9_CE`, `TXX9_IMCLK`.

## Control Flow
Mostly declarative, but the file reflects the boot-time sequencing model: board code populates resource data, then early arch init calls the exported initialization hooks in board-specific order.

## Dependencies
Direct dependencies: `linux/init.h`, `linux/ioport.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by TXx9 board files, platform-device setup, resource registration, and common bring-up code across multiple Toshiba MIPS boards.

## Risks
Integration drift is the main risk because these helpers coordinate many peripherals. Missing a hook or using inconsistent resources can break early console, watchdog, or storage bring-up.

## Test/Build Signals
Build behavior depends on `CONFIG_PCI`, `CONFIG_EARLY_PRINTK`. Extern or inline entry points exposed here include `txx9_reg_res_init`, `early_serial_txx9_setup`, `txx9_wdt_init`, `txx9_wdt_now`, `txx9_spi_init`, `txx9_ethaddr_init`, `txx9_sio_init`, `txx9_sio_putchar_init`.
