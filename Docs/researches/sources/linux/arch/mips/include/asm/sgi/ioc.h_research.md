# Research: sources/linux/arch/mips/include/asm/sgi/ioc.h

## Purpose
This header describes the SGI IOC block used on certain IP22-class systems. It covers UART, keyboard/mouse, interrupt controller, panel/system ID, DMA selection, reset/write control, and FullHouse-specific external IO status.

## Important APIs/Data Structures
Key structures are `sgioc_uart_regs`, `sgioc_keyb_regs`, `sgint_regs`, and `sgioc_regs`. Important constants include `SGINT_ISTAT*` interrupt bits, timer-control masks like `SGINT_TCWORD_*`, panel bits like `SGIOC_PANEL_POWERON`, system-ID helpers such as `SGIOC_SYSID_FULLHOUSE`, and control fields for `dmasel`, `reset`, and `write`. Globals `sgioc`, `sgint`, `sgi_ioc_reset`, and `sgi_ioc_write` expose access and software-shadowed register state.

## Control Flow
This header implies multiple device-control flows. Drivers interact with single-byte registers spaced on 32-bit boundaries, configure interrupt masks in `sgint_regs`, use the 8254-compatible timer registers, and drive board-control behavior through reset, panel, and write-control bits. The comment warns that word accesses are invalid, so all interactions must respect the byte-wide register model.

## Dependencies
Dependencies include `linux/types.h` and `asm/sgi/pi1.h`. The file assumes platform code maps the IOC MMIO region and initializes the exported global pointers.

## Integration Points
SGI serial, keyboard, timer, interrupt, panel, and board-detection code all use this header. `ip22.h` in particular builds its IRQ numbering model on top of the local interrupt bits defined here.

## Risks
The access-width requirement is the main hazard. The header explicitly warns that word accesses cause bad behavior. The software-shadowed `sgi_ioc_reset` and `sgi_ioc_write` also mean callers must coordinate read-modify-write behavior carefully because the hardware registers themselves are write-only or awkward to read back.

## Test/Build Signals
Build signals include correct use by IP22 support code. Runtime signals would include working UART/keyboard IO, valid system-ID detection, correct interrupt masking, and reliable front-panel or reset-line behavior.
