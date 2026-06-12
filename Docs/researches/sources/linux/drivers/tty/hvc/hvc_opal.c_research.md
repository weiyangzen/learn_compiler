# Research: sources/linux/drivers/tty/hvc/hvc_opal.c

## Purpose
This file provides the PowerNV OPAL HVC backend. It supports OPAL raw consoles and OPAL HVSI consoles, including early boot `udbg` output/input and platform-driver probing from device tree nodes.

## Important APIs/data structures
`struct hvc_opal_priv` records the protocol (`HV_PROTOCOL_RAW` or `HV_PROTOCOL_HVSI`) and, for HVSI, embeds `struct hvsi_priv`. `hvc_opal_raw_ops` uses `opal_get_chars`, `opal_put_chars`, and `opal_flush_chars`; `hvc_opal_hvsi_ops` wraps the reusable HVSI library and OPAL atomic put calls. `hvc_opal_privs[]` maps term numbers to private state.

## Control flow
Early init finds the stdout OPAL serial node, determines protocol, sets `udbg` callbacks, optionally performs HVSI establishment, adds a preferred `hvc` console, and calls `hvc_instantiate()`. Platform probing validates compatible strings, allocates or reuses the boot private state, maps an IRQ from device tree or OPAL event, allocates the HVC tty, and marks IRQs shared. Remove tears down HVC and frees private state when not the boot object.

## Dependencies
It depends on OPAL firmware APIs, Open Firmware device tree APIs, platform driver registration, IRQ mapping, `asm/hvsi.h`, `asm/udbg.h`, and the HVC/HVSI common code.

## Integration points
The file integrates with `hvc_console.c` through `hv_ops`, `hvc_alloc()`, and `hvc_instantiate()`. HVSI operation is delegated to `hvsi_lib.c`. Early debug hooks are exposed through `udbg_putc`, `udbg_getc`, and `udbg_getc_poll`.

## Risks
Term numbers index `hvc_opal_privs[]`, so out-of-range or duplicate term numbers are risky. HVSI requires atomic packet writes to avoid packet corruption. Missing IRQ mappings fall back to OPAL events; failure leaves the device unregistered.

## Test/build signals
Build coverage requires PowerNV OPAL support. Runtime signals include probe messages naming raw or HVSI protocol, `/dev/hvc*` creation, boot console reuse, OPAL event or IRQ registration, early debug output, and successful HVSI modem-control operations when using HVSI.
