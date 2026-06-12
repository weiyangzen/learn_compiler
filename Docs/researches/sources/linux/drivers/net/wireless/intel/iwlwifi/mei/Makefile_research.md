# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/Makefile

## Purpose
This Makefile defines how the iwlwifi MEI companion module is built. It assembles `iwlmei.o` when `CONFIG_IWLMEI` is enabled and adds optional tracing support when device tracing is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_IWLMEI) += iwlmei.o` gates the module on the kernel configuration.
- `iwlmei-y` includes `main.o` and `net.o`.
- `iwlmei-$(CONFIG_IWLWIFI_DEVICE_TRACING)` conditionally includes `trace.o`.
- `CFLAGS_trace.o := -I$(src)` and `ccflags-y += -I $(src)/../` adjust include paths for local trace and parent iwlwifi headers.

## Control Flow
Kbuild evaluates configuration symbols and expands the object list. There is no runtime control flow in this file.

## Dependencies
It depends on Kbuild variables, `CONFIG_IWLMEI`, `CONFIG_IWLWIFI_DEVICE_TRACING`, and source files in the same MEI directory plus parent iwlwifi headers.

## Integration Points
The build output provides the `iwlmei` module that exports the APIs declared in `mei/iwl-mei.h`. Conditional trace object inclusion connects MEI code to the iwlwifi device tracing configuration.

## Risks
Missing include paths can break generated trace compilation. If `CONFIG_IWLMEI` is disabled, callers rely on inline stubs in `iwl-mei.h` rather than module symbols. Object list drift can omit source files from the module.

## Test/Build Signals
Build signals are successful `iwlmei.o` construction with and without `CONFIG_IWLWIFI_DEVICE_TRACING`, and correct absence of the module when `CONFIG_IWLMEI=n`.
