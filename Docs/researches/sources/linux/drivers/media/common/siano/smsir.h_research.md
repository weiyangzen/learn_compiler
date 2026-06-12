# Research: sources/linux/drivers/media/common/siano/smsir.h

## Purpose
`smsir.h` defines the Siano IR state embedded in core devices and declares the optional rc-core integration functions. It lets the core compile whether IR support is enabled or configured out.

## Important APIs/Data Structures
`struct ir_t` stores the rc-core device pointer, display name, physical path, keymap name, timeout, and controller id. The real or stubbed APIs are `sms_ir_init()`, `sms_ir_exit()`, and `sms_ir_event()`, controlled by `CONFIG_SMS_SIANO_RC`.

## Control Flow
When IR is enabled, the core calls `sms_ir_init()` during startup, `sms_ir_event()` for firmware sample indications, and `sms_ir_exit()` during teardown. When disabled, inline stubs return success or do nothing, allowing the rest of the core flow to remain unchanged.

## Dependencies
The header includes Linux input and media rc-core definitions and forward-declares `struct smscore_device_t`. It is included by `smscoreapi.h` because the core device embeds `struct ir_t`.

## Integration Points
The embedded `ir_t` connects `smscore_device_t` to `smsir.c` and rc-core. Conditional stubs integrate with Kconfig so Siano core and DVB functionality are not forced to depend on IR decoding.

## Risks
The inline stubs silently discard IR events when support is disabled, which is intentional but can confuse diagnostics if config is overlooked. The header exposes a mutable `char *rc_codes` keymap pointer, so board data lifetime must outlive the rc device.

## Test/Build Signals
Build signals include successful compilation in both IR-enabled and IR-disabled configurations. Runtime signals include rc device registration when enabled, no missing-symbol failures when disabled, and no impact on DVB tuning or core startup if IR setup is absent.
