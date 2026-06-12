# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-privacy.h

## Purpose
This header provides the Dell privacy subdriver interface to other Dell WMI code while compiling to harmless stubs when privacy support is disabled.

## Important APIs/data structures
The API consists of `dell_privacy_has_mic_mute()`, `dell_privacy_process_event()`, `dell_privacy_register_driver()`, and `dell_privacy_unregister_driver()`. With `CONFIG_DELL_WMI_PRIVACY` enabled, these are implemented in `dell-wmi-privacy.c`; otherwise inline stubs return no capability, no event handling, and successful no-op registration.

## Control flow
There is no runtime control flow in this file beyond conditional inline definitions. It lets callers such as `dell-wmi-base.c` call the privacy hooks unconditionally.

## Dependencies
It depends on Kconfig symbol `CONFIG_DELL_WMI_PRIVACY` and the implementation module exporting the real functions when enabled.

## Integration points
The header is included by Dell WMI base so privacy events and driver lifecycle can be optional without preprocessor clutter in the caller.

## Risks
When privacy is compiled out, privacy events fall back to generic Dell WMI key handling or are ignored, so systems with hardware privacy controls lose the specialized micmute/camera behavior.

## Test/build signals
Build signals are successful compilation in both enabled and disabled privacy configurations. Runtime signal with privacy disabled is no registered Dell privacy WMI subdriver and false return from `dell_privacy_has_mic_mute()`.
