# Research: sources/linux/drivers/pinctrl/pinctrl-pic32.h

## Purpose

`pinctrl-pic32.h` is the private register-offset header for `pinctrl-pic32.c`. It names the PIC32 port control registers used for GPIO, pin configuration, and change-notification interrupts, and it names the Peripheral Pin Select input and output registers used by the mux tables in the C file.

The header has no executable code. Its purpose is to keep the large PIC32 register vocabulary out of the driver logic and provide readable symbolic offsets for table-driven mux registration.

## Important APIs/Data Structures

- Port register offsets include `ANSEL_REG`, `TRIS_REG`, `PORT_REG`, `LAT_REG`, `ODCU_REG`, `CNPU_REG`, `CNPD_REG`, `CNCON_REG`, `CNEN_REG`, `CNSTAT_REG`, `CNNE_REG`, and `CNF_REG`.
- Input PPS register offsets include macros such as `INT1R`, timer clock inputs (`T2CKR` through `T9CKR`), input capture registers (`IC1R` through `IC9R`), UART receive/CTS registers, SPI data/select input registers, CAN receive registers, and reference clock inputs.
- Output PPS register offsets include macros for remappable port output registers such as `RPA14R`, `RPB0R`, `RPC1R`, `RPD0R`, `RPE3R`, `RPF0R`, and `RPG9R`.
- The include guard is `PINCTRL_PINCTRL_PIC32_H`.

## Control Flow

There is no control flow in this header. Control flow is created by the including C file when it uses these constants to compute MMIO addresses.

The GPIO and pinconf paths add these port offsets to each bank's MMIO base. The pinmux tables embed the input and output PPS offsets in `PIC32_PINCTRL_FUNCTION()` entries; `pic32_pinmux_enable()` later writes the selected mux value to `pctl->reg_base + muxreg`.

## Dependencies

The header is private to the PIC32 pinctrl implementation and depends only on the C preprocessor. It is included by `pinctrl-pic32.c`, which also uses PIC32 set/clear alias helpers from platform data to write some of the port register offsets defined here.

The constants are hardware contract data: changing an offset changes the MMIO target of GPIO, pinconf, IRQ, or PPS operations.

## Integration Points

`pinctrl-pic32.c` integrates this header in two ways. First, the GPIO and IRQ callbacks use port register offsets such as `ANSEL_REG`, `TRIS_REG`, `CNEN_REG`, `CNNE_REG`, and `CNF_REG`. Second, the large pin group/function table uses PPS register offsets such as `U1RXR`, `SDI1R`, `RPD0R`, and `RPG9R`.

The header therefore bridges readable function table declarations and actual hardware register layout. It should remain synchronized with the PIC32MZDA reference manual and any platform-data helper macros that transform base offsets into set/clear aliases.

## Risks

- A wrong offset silently programs a different hardware register; the table-driven design makes such bugs appear as bad muxing, GPIO direction, or IRQ behavior at runtime.
- The header does not encode register access width, bank stride, or set/clear alias offsets; users must combine these offsets with the correct access conventions.
- Only the offsets needed by the current C file are defined. Extending PIC32 support to additional devices may require new or different PPS offsets.
- The output PPS list is sparse, matching remappable pins rather than every logical port pin. New table entries must not assume sequential coverage.

## Test/Build Signals

Build signals are mostly indirect: missing macros break `pinctrl-pic32.c`, while wrong values compile cleanly. Runtime validation should read back PPS registers after mux changes and inspect port register effects after GPIO, pinconf, and IRQ setup.

Hardware-oriented tests should cover at least one input PPS register, one output PPS register from several port banks, analog/digital toggling through `ANSEL_REG`, direction changes through `TRIS_REG`, and change-notification interrupt setup through `CNEN_REG`, `CNNE_REG`, and `CNCON_REG`.
