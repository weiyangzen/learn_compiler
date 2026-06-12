# Research: sources/linux/net/ife/Kconfig

## Purpose
This Kconfig fragment defines the build-time switch for the Inter-FE (IFE) encapsulation subsystem based on the IETF ForCES InterFE LFB work.

## Important APIs and Data Structures
- `menuconfig NET_IFE` is a tristate option named "Inter-FE based on IETF ForCES InterFE LFB".
- The option defaults to `n`.
- When enabled as a module, the help text identifies the module name as `ife`.

## Control Flow
There is no runtime control flow. During kernel configuration, enabling `NET_IFE` controls whether the IFE implementation is built in, built as a module, or omitted.

## Dependencies
This option declares no explicit dependencies or selects. It relies on networking infrastructure at compile/link time through the corresponding Makefile and `ife.c`.

## Integration Points
`sources/linux/net/ife/Makefile` consumes `CONFIG_NET_IFE` with `obj-$(CONFIG_NET_IFE) += ife.o`. Traffic-control actions or other users of `<net/ife.h>` can link to exported IFE helpers only when this option is available.

## Risks
Because the option has no dependency constraints, missing implicit dependencies would surface as compile/link failures rather than Kconfig prevention. Defaulting to off minimizes build exposure for users who do not need IFE encapsulation.

## Test and Build Signals
Configuration tests should cover `NET_IFE=n`, `NET_IFE=m`, and `NET_IFE=y`. Build output should include `ife.o` only for module/built-in configurations, and module builds should produce an `ife` module.
