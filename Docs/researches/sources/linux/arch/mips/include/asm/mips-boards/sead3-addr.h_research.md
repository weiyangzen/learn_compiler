# Research: sources/linux/arch/mips/include/asm/mips-boards/sead3-addr.h

## Purpose
This header provides the physical address map for the SEAD-3 board. It enumerates register blocks, memory windows, CPLD registers, USB, SRAM, UARTs, Ethernet, flash, and GIC-visible regions.

## Important APIs/data structures
- Target-region constants such as `SEAD3_SD_SPDCNF`, `SEAD3_CFG`, `SEAD3_GIC_BASE_ADDRESS`, `SEAD3_USB_HS_BASE`, `SEAD3_SRAM`, `SEAD3_FPGA`, `SEAD3_BOOT_FLASH`.
- Status/control register bits such as `SEAD3_PI_PIC32_USB_STATUS_*` and `SEAD3_CPLD_PI_DEVRST_IC32_RST`.

## Control flow
No executable logic is present. Board code uses the constants to:
1. Map or directly access specific peripheral windows.
2. Read status bits or assert device reset bits.
3. Feed fixed base addresses into higher-level subsystems like the GIC or UART drivers.

## Dependencies
- None directly; consumers need MMIO helpers and board-specific initialization context.

## Integration points
- SEAD-3 platform setup, GIC initialization, USB bring-up, CPLD interaction, UART setup, Ethernet, and flash probing.

## Risks
- Absolute addresses assume one exact board layout.
- The file contains several `RESERVED` ranges, so consumers must avoid accidental overlap or undocumented usage.
- There is no type safety or accessor abstraction around these addresses.

## Test/build signals
- Build signal is correct inclusion in SEAD-3 board code.
- Runtime signals are successful access to expected peripherals at these fixed locations.
