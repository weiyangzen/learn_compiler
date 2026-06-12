# Research: sources/linux/drivers/platform/chrome/cros_typec_altmode.h

## Purpose
This header exposes the Chrome EC Type-C alternate-mode registration helpers used by the Chrome EC Type-C driver, with compile-time fallbacks when DisplayPort or Thunderbolt altmode support is disabled.

## Important APIs/Data Structures
The declarations are `cros_typec_register_displayport`, `cros_typec_displayport_status_update`, and `cros_typec_register_thunderbolt`. The header forward-declares `struct cros_typec_port`, `struct typec_altmode`, `struct typec_altmode_desc`, and `struct typec_displayport_data`.

## Control Flow
When DP altmode support is enabled, callers get the full Chrome EC wrapper that installs custom altmode operations. Otherwise the inline fallback simply registers the altmode with `typec_port_register_altmode`, and status updates become no-ops. Thunderbolt behaves similarly: enabled builds use the Chrome EC custom registration helper, disabled builds fall back to direct Type-C registration.

## Dependencies
The header depends on kconfig `IS_ENABLED`, USB Type-C core declarations, and the `cros_typec_port` shape expected by the fallback inline functions, specifically access to `port->port`.

## Integration Points
This is the local contract between `cros_ec_typec` and `cros_typec_altmode.c`. It lets the main Chrome EC Type-C code compile across kernel configurations without duplicating `#ifdef` blocks at each call site.

## Risks
The fallback helpers do not install Chrome EC AP-mode-entry or VDM handling behavior, so runtime behavior changes substantially when altmode support is disabled. Because the fallback references `port->port` through an incomplete type, users must include this header in contexts where the full `struct cros_typec_port` is already visible.

## Test/Build Signals
Build all combinations of DP and Thunderbolt altmode configs. Validate that enabled builds link to the implementation file and disabled builds still register plain altmodes without unresolved symbols.
