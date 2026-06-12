# Research: sources/linux/include/soc/sifive/sifive_ccache.h

## Purpose
This header declares notifier registration APIs for SiFive Composable Cache Controller error events and defines cache error type identifiers.

## Important APIs/Data Structures
The APIs are `register_sifive_ccache_error_notifier(struct notifier_block *nb)` and `unregister_sifive_ccache_error_notifier(struct notifier_block *nb)`. Error types are `SIFIVE_CCACHE_ERR_TYPE_CE` for correctable errors and `SIFIVE_CCACHE_ERR_TYPE_UE` for uncorrectable errors.

## Control Flow
Interested clients register a notifier block to receive cache error notifications, handle events according to type, and unregister when no longer needed.

## Dependencies
The header references `struct notifier_block` but does not include the notifier header directly; consumers must have the type available through include order or implementation headers.

## Integration Points
It integrates with SiFive cache controller drivers, EDAC/RAS handling, logging, and platform error-management code that reacts to cache correctable or uncorrectable errors.

## Risks
Notifier lifetime must be managed carefully to avoid callbacks into freed memory. The small integer error type contract must match the notifier payload semantics implemented elsewhere.

## Test/Build Signals
Build signals include notifier users compiling and linking against the registration functions. Runtime signals include notifier callbacks firing for injected or observed cache errors and successful unregister without later callbacks.
