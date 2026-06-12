# Research: sources/linux/drivers/parisc/asp.c

## Purpose
`asp.c` implements the ASP/Cutoff GSC ASIC driver for PA-RISC systems. It initializes the ASP interrupt controller region, claims the hardwired GSC interrupt, registers common GSC ASIC state, assigns IRQs to known ASP child devices, programs the VIPER interrupt word, and optionally registers old ASP chassis LED support.

## Important APIs and Data Structures
- Static `struct gsc_asic asp` stores ASP ASIC state shared with GSC helpers.
- `asp_choose_irq()` maps child `sversion` values to local ASP IRQ lines and optional auxiliary IRQs.
- `asp_init_chip()` is the probe function that reads hardware version, claims the GSC IRQ, requests the interrupt handler, programs VIPER, calls GSC common setup, fixes child/sibling IRQs, and registers LEDs when enabled.
- `asp_tbl` matches PA-RISC bus adapter devices with sversion `0x00070`.
- `asp_driver` registers with the PA-RISC device core through `arch_initcall(asp_init)`.

## Control Flow
- Probe reads the ASP version byte at `dev->hpa.start + ASP_VER_OFFSET`, names the ASIC `Asp` or `Cutoff`, and sets `asp.hpa` to the interrupt register base `ASP_INTERRUPT_ADDR` rather than the firmware-reported special-register base.
- The driver claims hardcoded GSC IRQ 3 with `gsc_claim_irq()`, constructs `asp.eim`, and attaches `gsc_asic_intr` with `request_irq()`.
- It programs `VIPER_INT_WORD` so VIPER raises the ASP IRQ, then calls `gsc_common_setup()`.
- IRQ fixup runs for both `dev` children and the parent device because Mongoose is a sibling of ASP, not a child.
- If `CONFIG_CHASSIS_LCD_LED` is enabled, `register_led_driver()` exposes old ASP LED control at `ASP_LED_ADDR`.

## Dependencies
- PA-RISC GSC helpers from `gsc.h`, PA-RISC device registration, raw I/O access, Linux IRQ APIs, and optional LED support from `<asm/led.h>`.
- Build inclusion comes through `CONFIG_GSC_LASI` in the PA-RISC Makefile.

## Integration Points
- `gsc_common_setup()` and `gsc_fixup_irqs()` connect this ASIC to the broader GSC bus enumeration.
- Child drivers depend on `dev->irq` and `dev->aux_irq` assigned here for SCSI, LAN, HIL, Centronics, RS232, EISA, graphics, audio, FDDI, and related ASP devices.
- The generic `gsc_asic_intr` handler processes the interrupt once registered by this driver.

## Risks
- IRQ mappings are hardcoded by `sversion` and hardware path; new or misreported firmware IDs will remain unassigned.
- `ASP_INTERRUPT_ADDR`, `ASP_LED_ADDR`, and `VIPER_INT_WORD` are fixed physical addresses; incorrect platform matching could write the wrong hardware location.
- Error handling returns after failed setup but does not undo all earlier partial state, such as a successfully claimed GSC IRQ if later `request_irq()` or setup fails.
- Probe assumes the special ASP register range and interrupt/status/LED range split described in the comments.

## Test and Build Signals
- Build with `CONFIG_GSC_LASI` and optionally `CONFIG_CHASSIS_LCD_LED`.
- Runtime boot logs should report `Asp` or `Cutoff` version and address.
- Device enumeration should show expected IRQ assignments for known ASP children and functioning chassis LEDs when configured.
- Regression coverage should include failure injection for GSC IRQ claim, `request_irq()`, and `gsc_common_setup()`.
