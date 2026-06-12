# Research: sources/linux/drivers/usb/chipidea/host.h

## Purpose
`host.h` provides the internal host-role interface for the ChipIdea core while allowing builds without host support to compile.

## Important APIs/Data Structures
When `CONFIG_USB_CHIPIDEA_HOST` is enabled it declares `ci_hdrc_host_init`, `ci_hdrc_host_destroy`, and `ci_hdrc_host_driver_init`. Otherwise static inline stubs return `-ENXIO` or do nothing.

## Control Flow
The header has only compile-time control. `core.c` can call these functions unconditionally in host-capable paths and rely on stubs to report host absence when the feature is disabled.

## Dependencies
It depends on `struct ci_hdrc` being declared by including context, normally through `ci.h`.

## Integration Points
`core.c` calls `ci_hdrc_host_driver_init` at module init, `ci_hdrc_host_init` during probe based on `dr_mode`, and `ci_hdrc_host_destroy` during remove/error unwind. The real definitions are in `host.c`.

## Risks
The stub return value drives role availability. A platform requesting host or OTG mode with host disabled may fail probe or fall back to gadget only depending on `dr_mode` and other role availability. The header cannot verify EHCI dependencies; those are Kconfig/Makefile responsibilities.

## Test/Build Signals
Build signals are successful host-enabled and host-disabled configurations. Runtime signals include `ci_hdrc_probe` reporting unsupported host only when expected and correct role availability from `ci_hdrc_query_available_role`.
