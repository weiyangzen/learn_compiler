# Research: sources/linux/arch/alpha/include/asm/console.h

## Purpose
This header declares the Alpha SRM console callback API and related initialization hooks used by early boot and console support code.

## Important APIs/data structures
- Firmware callback declarations: `callback_puts`, `callback_getc`, `callback_open_console`, `callback_close_console`, `callback_open`, `callback_close`, `callback_read`, `callback_getenv`, `callback_setenv`, `callback_save_env`.
- Higher-level helpers: `srm_fixup`, `srm_puts`, `srm_printk`.
- Initialization state: `callback_init_done`, `callback_init(void *)`.
- Forward declarations for `struct crb_struct` and `struct hwrpb_struct`.

## Control flow
No executable logic exists here. The header defines the call surface for interacting with SRM firmware and the console callback block.

## Dependencies
- UAPI console constants in `uapi/asm/console.h`.
- C callers in boot code and later console support.

## Integration points
- Used heavily by Alpha boot loaders (`bootp.c`, `bootpz.c`, `main.c`) and any SRM-aware runtime code.
- Bridges HWRPB/CRB firmware data with callable console services.

## Risks
- Early-boot users must obey firmware and stack-safety restrictions; the interface itself does not encode those constraints.
- Mismatched callback signatures would break firmware interaction immediately.

## Test/build signals
- Build signal is successful linkage against the SRM support implementation.
- Runtime signal is correct console output, input, and environment-variable access on SRM systems.
