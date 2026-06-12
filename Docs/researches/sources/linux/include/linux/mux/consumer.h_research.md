# Research: sources/linux/include/linux/mux/consumer.h

## Purpose
This header defines the consumer-facing API for the Linux multiplexer subsystem. Drivers use it to acquire mux controls or preconfigured mux states, select or try-select states, wait after selection, and deselect when finished.

## Important APIs/Data Structures
- Opaque `struct mux_control` and `struct mux_state` represent mux resources.
- `mux_control_states()` returns the number of possible states for a control.
- `mux_control_select_delay()`, `mux_state_select_delay()`, and their `try_select` variants select mux state with optional post-select delay.
- `mux_control_select()`, `mux_state_select()`, `mux_control_try_select()`, and `mux_state_try_select()` are zero-delay wrappers.
- `mux_control_deselect()` and `mux_state_deselect()` release active selections.
- `mux_control_get*()`/`put()` and devm `devm_mux_*_get*()` helpers manage acquisition.

## Control Flow
With `CONFIG_MULTIPLEXER` enabled, the header exposes core subsystem functions. Without it, inline stubs return `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, or `NULL` for optional getters, allowing consumer drivers to compile while gracefully detecting missing support.

## Dependencies
The header includes `linux/compiler.h` and relies on common error-pointer and errno definitions provided through normal kernel include context. It forward-declares `struct device`, `struct mux_control`, and `struct mux_state`.

## Integration Points
Consumers integrate with mux providers registered through the driver API. Device-managed getters tie mux resource lifetime to the `struct device`, and optional getters let drivers support hardware variants without muxes.

## Risks
Consumers must match every successful select with deselect according to subsystem expectations. Optional getters returning `NULL` must be distinguished from error pointers. When multiplexer support is disabled, required mux use fails at runtime with `-EOPNOTSUPP`.

## Test/Build Signals
Build signals include both `CONFIG_MULTIPLEXER=y/m` and disabled configurations. Runtime tests should cover required versus optional mux acquisition, select/deselect pairing, try-select contention behavior, and delay handling.
