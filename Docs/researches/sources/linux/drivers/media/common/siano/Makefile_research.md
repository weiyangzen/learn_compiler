# Research: sources/linux/drivers/media/common/siano/Makefile

## Purpose
`siano/Makefile` defines object composition for Siano common MDTV support, DVB integration, optional IR support, and optional debugfs support.

## Important APIs/Data Structures
- `smsmdtv-objs` starts with `smscoreapi.o`, `sms-cards.o`, and `smsendian.o`.
- `smsdvb-objs` starts with `smsdvb-main.o`.
- `obj-$(CONFIG_SMS_SIANO_MDTV)` builds `smsmdtv.o` and `smsdvb.o`.
- Conditional blocks append `smsir.o` for `CONFIG_SMS_SIANO_RC=y` and `smsdvb-debugfs.o` for `CONFIG_SMS_SIANO_DEBUGFS=y`.

## Control Flow
There is no runtime flow. The Makefile assembles composite objects according to Kconfig symbols.

## Dependencies
- Depends on the symbols declared in `Kconfig`.
- Assumes the common object provides board/core/endian symbols used by transport and DVB layers.

## Integration Points
- `sms-cards.c` is part of the common `smsmdtv.o` module.
- Optional remote-control functionality is compiled into the common module when enabled.
- Optional debugfs functionality is compiled into the DVB module when enabled.

## Risks
- Optional object inclusion is only for built-in `y` checks in the conditional blocks; module-valued symbols need to match Kbuild semantics expected by the surrounding configuration.
- Link failures will occur if code references `smsir` or debugfs symbols without the matching conditional object.

## Test/Build Signals
- Build with `CONFIG_SMS_SIANO_MDTV` should produce both common and DVB composite objects.
- Build with RC enabled should include `smsir.o`.
- Build with debugfs enabled should include `smsdvb-debugfs.o`.
