# Research: sources/linux/drivers/media/cec/core/Makefile

## Purpose
This Makefile builds the CEC framework aggregate object and conditionally includes optional core components.

## Important APIs/Data Structures
`cec-objs` always includes `cec-core.o`, `cec-adap.o`, and `cec-api.o`. Optional additions are `cec-notifier.o` for `CONFIG_CEC_NOTIFIER`, `cec-pin.o` for `CONFIG_CEC_PIN`, and `cec-pin-error-inj.o` for `CONFIG_CEC_PIN_ERROR_INJ`. `obj-$(CONFIG_CEC_CORE) += cec.o` emits the aggregate.

## Control Flow
kbuild constructs `cec.o` from the base object list plus optional pieces selected by Kconfig. The resulting object is built as built-in or module according to `CONFIG_CEC_CORE`.

## Dependencies
The file depends on Kconfig symbols defined in `drivers/media/cec/Kconfig` and selected by CEC drivers. Optional objects rely on their matching source files and headers.

## Integration Points
This file binds the CEC character-device core, adapter state machine, ioctl API, notifier bridge, software-pin engine, and debugfs error-injection support into one framework object used by all CEC drivers.

## Risks
Leaving optional objects out when their APIs are selected causes unresolved symbols for drivers such as GPIO CEC or notifier users. Adding optional source without matching Kconfig gating can make debugfs or pin-only code appear in unsupported configurations.

## Test/Build Signals
Signals include successful CEC builds with just `CEC_CORE`, with notifier users, with `CEC_PIN`, and with `CEC_PIN_ERROR_INJ`. Symbol-resolution failures in CEC drivers usually indicate a mismatch between Kconfig selects and this object list.
