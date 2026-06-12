# Research: sources/linux/include/linux/mfd/mc13xxx.h

## Purpose
This shared MC13xxx header defines the common MFD API for Freescale/NXP MC13xxx PMIC-family devices. It provides locking, register I/O, IRQ management, ADC conversion, regulator/LED/button/touchscreen/codec platform data, and shared register/bit definitions.

## Important APIs/Data Structures
Important APIs include `mc13xxx_lock()`, `mc13xxx_unlock()`, `mc13xxx_reg_read()`, `mc13xxx_reg_write()`, `mc13xxx_reg_rmw()`, `mc13xxx_irq_request()`, `mc13xxx_irq_free()`, `mc13xxx_irq_status()`, `mc13xxx_irq_mask()`, `mc13xxx_irq_unmask()`, `mc13xxx_get_flags()`, and `mc13xxx_adc_do_conversion()`. Data structures include regulator init/platform data, LED platform data, button platform data, touchscreen platform data, codec platform data, and the top-level `struct mc13xxx_platform_data`.

## Control Flow
Child drivers obtain a `struct mc13xxx *` parent handle, lock it when needed, use common register read/write/RMW helpers, request or mask IRQs by common IRQ number, and invoke ADC conversion with mode/channel/timing arguments. Platform data flags determine whether touchscreen, codec, ADC, and RTC child functionality is enabled.

## Dependencies
The header includes `<linux/interrupt.h>` for `irq_handler_t` and IRQ interfaces. It forward-declares `struct mc13xxx` and `struct regulator_init_data`, and relies on standard kernel types such as `u8`, `u32`, and `bool`.

## Integration Points
Chip-specific headers such as MC13783 and MC13892 include this file and add their own IDs. Regulator, LED, input-button, touchscreen, codec, ADC, and RTC drivers integrate through the structures and flags here. IRQ integration is centralized around the common MC13xxx IRQ numbers.

## Risks
The API exposes both locking and register access, so callers must respect the expected locking discipline around multi-step hardware updates. LED and ADC bit macros encode 24-bit-style PMIC register fields; incorrect masks can disturb unrelated fields. The inline `mc13xxx_irq_request_nounmask()` currently aliases the normal request path, so callers must not rely on separate unmask semantics from the name alone.

## Test/Build Signals
Build signals include compilation of all MC13xxx chip-specific headers and child drivers. Runtime signals include successful register RMW operations, IRQ request/free/status behavior, ADC conversions for touchscreen and channels, and child device creation matching `MC13XXX_USE_*` platform flags.
